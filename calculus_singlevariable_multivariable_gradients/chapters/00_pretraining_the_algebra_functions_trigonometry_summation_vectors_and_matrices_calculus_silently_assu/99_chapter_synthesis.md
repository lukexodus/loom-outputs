## Chapter 0 Synthesis: Pre-training: the algebra, functions, trigonometry, summation, vectors, and matrices calculus silently assumes

This chapter is a toolkit. Functions are rules, algebra rewrites them without changing their values, slopes measure how they change, trig and vectors describe direction, and matrices carry those ideas to lists of numbers. Every later calculus idea reuses these pieces, so the goal here is knowing which tool to reach for and why it works.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Function: one output per input<br/>domain, range, graph"]
    C["Composition: inner runs first, outer last"]
    ALG["Algebra toolkit: expand, factor,<br/>fractions, conjugates"]
    SOLVE["Solving: zero-product, substitution, elimination"]
    LINE["Lines and secant slope:<br/>average rate of change"]
    ABS["Absolute value: distance and closeness"]
    EXP["Exponents and logs: an inverse pair"]
    SUM["Summation: many terms, closed forms"]
    TRIG["Unit circle: radians, sine, cosine"]
    VEC["Vectors: dot product, norm, angle"]
    MAT["Matrices: linear maps, products, rotations"]
    P1["Preview: derivative<br/>shrink the secant to a tangent"]
    P2["Preview: chain rule<br/>change passes through each stage"]
    P3["Preview: gradient<br/>a vector of slopes"]

    F -->|"two functions chained"| C
    F -->|"two graph points define"| LINE
    ALG -->|"simplifies the slope formula"| LINE
    ALG -->|"factored form exposes zeros"| SOLVE
    F -->|"set output equal to a target"| SOLVE
    ABS -->|"how close is close"| LINE
    F -->|"one-to-one allows undoing"| EXP
    EXP -->|"products become sums"| SUM
    SUM -->|"dot product is a sum of products"| VEC
    TRIG -->|"cosine of the angle between"| VEC
    TRIG -->|"columns of a rotation"| MAT
    VEC -->|"rows dotted with columns"| MAT
    C -->|"same order-sensitive pipeline"| MAT
    LINE -.-> P1
    C -.-> P2
    VEC -.-> P3

    classDef preview stroke-dasharray: 5 5
    class P1,P2,P3 preview
```

**How to read the map.** Solid arrows are things you can use now. Dashed boxes are previews only. Three chains matter most:

- **Function → composition → matrix product.** The same "do this, then that" structure appears with numbers, formulas, and lists of numbers.
- **Function → lines → secant slope.** A secant slope is just the output change divided by the input change, over an interval.
- **Trig → vectors → matrices.** The unit circle gives the cosine that sets the dot-product angle and the columns of a rotation.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Failure mode and quick check |
| --- | --- | --- | --- |
| **Domain** vs **range** | You ask "which inputs are allowed?" Look for zero denominators, even roots of negatives, and real-world limits. | You ask "which outputs actually occur?" Look at the graph's heights. | Mixing them up. Test: domain is read on the $x$-axis, range on the $y$-axis. |
| $f(g(x))$ vs $f(x)\cdot g(x)$ | Series: $g$'s output becomes $f$'s input. | Parallel: both rules get the same $x$, and the outputs are multiplied. | Treating a pipeline as a product. Check with $f=x^2$, $g=x+3$ at $x=1$: $f(g(1))=16$ but $f(1)g(1)=4$. |
| $f\circ g$ vs $g\circ f$ | Decide the order from the wording: whichever runs first is inner. | Swap only if the problem says so. | Assuming they are equal. $(x+3)^2$ differs from $x^2+3$. |
| **Expanding** vs **factoring** | You see brackets raised to a power or multiplied and want a sum of terms. | You see a sum of terms and want a product, such as to solve $=0$ or find a minimum. | Wrong direction for the goal. Multiply back out to check a factoring. |
| Cancel a **factor** vs cancel a **term** | The thing is multiplied across the whole numerator and the whole denominator. | It is added inside a sum, so factor first or do not cancel. | $\frac{x+3}{3}\neq x+1$. Test with $x=3$. |
| **Zero-product** vs **cancelling** a shared factor | A product equals $0$: branch on each factor. | Never cancel an unknown factor from both sides of an equation. | $x^2=3x$ gives $x=0$ **or** $x=3$. Cancelling $x$ loses $x=0$. |
| **Substitution** vs **elimination** | One variable is already isolated, such as $y=\dots$. | Coefficients already match or are easy to match. | A value that fits one equation is not a solution. It must fit all of them. |
| **Slope** $m$ vs $y/x$ | $m=\Delta y/\Delta x$ between any two points on a line. | $y/x$ equals the slope only for lines through the origin. | A secant slope describes an interval, not an instant. A vertical line has undefined slope, not zero. |
| $\log(MN)$ vs $\log(M+N)$ | Log of a **product**: it splits into a sum of logs. | Log of a **sum**: no splitting rule exists. | $\log(10+10)\neq\log10+\log10$ (since $\log_{10}20\neq2$). |
| $f^{-1}(x)$ vs $\frac{1}{f(x)}$ | $f^{-1}$ undoes $f$: $f(f^{-1}(y))=y$. | $\frac{1}{f(x)}$ is a reciprocal of the output. | The $-1$ is a label, not an exponent. Inverses need $f$ one-to-one. |
| **Radians** vs **degrees** | Use radians in $r\theta$, $\frac{r^2\theta}{2}$, and any software call. | Degrees only for reading an angle; convert first with $\text{rad}=\text{deg}\times\frac{\pi}{180}$. | Plugging $60$ into a formula that wants $\frac{\pi}{3}$. |
| $\sin^2\theta$ vs $\sin(a+b)$ rules | $\sin^2\theta$ means $(\sin\theta)^2$, and $\sin^2\theta+\cos^2\theta=1$. | $\sin(a+b)\neq\sin a+\sin b$ since sine is curved. | Counterexample: $a=b=\frac{\pi}{6}$ gives $\sin\frac{\pi}{3}=\frac{\sqrt3}{2}\neq1$. |
| $\lvert x-a\rvert<\delta$ vs $\lvert x-a\rvert>\delta$ | "Within $\delta$ of $a$": one interval $(a-\delta,a+\delta)$. | "Farther than $\delta$": two pieces, left and right. | Writing one interval for "greater than". Sketch the number line. |
| $\sum k^2$ vs $\left(\sum k\right)^2$ | Add the squares: $\frac{n(n+1)(2n+1)}{6}$. | Square the total: $\left(\frac{n(n+1)}{2}\right)^2$. | Linearity splits sums, not products. For $n=2$: $5$ vs $9$. |
| **Dot product** vs **entry-by-entry product** | Dot: multiply matching entries, then add. The result is one number. | Entry-by-entry gives a list again and is not composition. | A dot product can equal $0$ for nonzero vectors (perpendicular). |
| **Matrix product** $AB$ vs $BA$ | $AB$ means "do $B$, then $A$". | $BA$ reverses the order. | Not equal in general. Rotations about one point are the special family that commute. |

### Interleaved Practice Set

> [!question] **Problem 1: Pipeline, expansion, secant slope, closeness**  
> Let $g(x)=x+2$ (inner) and $f(u)=u^2$ (outer), and let $P(x)=f(g(x))$.  
> (a) Write $P(x)$, and write $g(f(x))$ to show the order matters.  
> (b) Find the average rate of change of $P$ from $x=1$ to $x=1+h$ for $h\neq0$, and simplify.  
> (c) How small must $\lvert h\rvert$ be for this slope to be within $0.1$ of $6$?

> [!check]- Answer & Why
>
> **(a)** $P(x)=(x+2)^2$, but $g(f(x))=x^2+2$. Swapping the order changes what each stage receives, so they differ. At $x=1$: $9$ vs $3$.
>
> **(b)** $P(1)=3^2=9$ and $P(1+h)=(3+h)^2=9+6h+h^2$. The cross term $6h$ appears because every term in one bracket meets every term in the other, so $(3+h)^2\neq 9+h^2$. Then
>
> $$
> \frac{P(1+h)-P(1)}{h}=\frac{6h+h^2}{h}=\frac{h(6+h)}{h}=6+h.
> $$
>
> Cancelling $h$ is legal because $h$ is a factor of the *whole* numerator and $h\neq0$. Numeric check with $h=1$: $P(2)=16$, so the slope is $\frac{16-9}{1}=7=6+1$ ✓.
>
> **(c)** The slope is $6+h$, so its distance from $6$ is $\lvert h\rvert$. We need $\lvert h\rvert<0.1$, meaning $-0.1<h<0.1$, with $h\neq0$ (the secant needs two distinct points). *Preview only:* shrinking $h$ pushes the slope toward $6$, which is the idea behind the derivative.

> [!question] **Problem 2: Domain, inequality, factoring, zero-product**  
> Let $h(x)=\sqrt{x^2-3x}$.  
> (a) Find the domain of $h$.  
> (b) Solve $h(x)=2$.  
> (c) Check each solution against the domain.

> [!check]- Answer & Why
>
> **(a)** An even root of a negative is outside the domain, so we need $x^2-3x\ge0$. Factor out the common factor: $x(x-3)\ge0$. The product is $0$ at $x=0$ and $x=3$. It is positive when both factors have the same sign: $x<0$ (both negative) or $x>3$ (both positive). Including the zeros, the domain is $x\le0$ or $x\ge3$. This "$\ge$" condition gives two pieces, not one interval.
>
> **(b)** $\sqrt{x^2-3x}=2$ means $x^2-3x=4$ (squaring both sides, which we check below). Move everything to one side: $x^2-3x-4=0$. Factor with product $-4$ and sum $-3$: $(x-4)(x+1)=0$. By the zero-product property, $x=4$ or $x=-1$. Follow both branches. Do not divide by anything.
>
> **(c)** $x=4$ satisfies $x\ge3$, and $\sqrt{16-12}=2$ ✓. $x=-1$ satisfies $x\le0$, and $\sqrt{1+3}=2$ ✓. Both solutions are valid. Because $\sqrt{\phantom{x}}$ gives only the non-negative root, the equation $h(x)=-2$ would have no solutions at all.

> [!question] **Problem 3: Unit circle, matrices, dot product**  
> Let $R(\theta)=\begin{pmatrix}\cos\theta&-\sin\theta\quad  \sin\theta&\cos\theta\end{pmatrix}$ and $\mathbf e=(1,0)$.  
> (a) Compute $R(\tfrac{\pi}{6})\mathbf e$, then apply $R(\tfrac{\pi}{6})$ again.  
> (b) Compare with $R(\tfrac{\pi}{3})\mathbf e$.  
> (c) Use the dot product to find the angle between the final vector and $\mathbf e$.  
> (d) What is the length of the arc this angle cuts on a circle of radius $3$?

> [!check]- Answer & Why
>
> **(a)** The first column of $R(\tfrac{\pi}{6})$ is $(\cos\tfrac{\pi}{6},\sin\tfrac{\pi}{6})=(\tfrac{\sqrt3}{2},\tfrac12)$, so $R(\tfrac{\pi}{6})\mathbf e=(\tfrac{\sqrt3}{2},\tfrac12)$. Apply it again: the first entry is $\tfrac{\sqrt3}{2}\cdot\tfrac{\sqrt3}{2}-\tfrac12\cdot\tfrac12=\tfrac34-\tfrac14=\tfrac12$, and the second is $\tfrac{\sqrt3}{2}\cdot\tfrac12+\tfrac12\cdot\tfrac{\sqrt3}{2}=\tfrac{\sqrt3}{2}$. The result is $(\tfrac12,\tfrac{\sqrt3}{2})$.
>
> **(b)** $R(\tfrac{\pi}{3})\mathbf e=(\cos\tfrac{\pi}{3},\sin\tfrac{\pi}{3})=(\tfrac12,\tfrac{\sqrt3}{2})$, which matches. This is $R(a)R(b)=R(a+b)$: turning twice is turning once by the total angle. The length is $\tfrac14+\tfrac34=1$ (Pythagorean identity), so the vector stays on the unit circle.
>
> **(c)** Both vectors have length $1$, so $\cos\theta=\mathbf v\cdot\mathbf e=\tfrac12\cdot1+\tfrac{\sqrt3}{2}\cdot0=\tfrac12$, giving $\theta=\tfrac{\pi}{3}$. This agrees with the rotation, as it must.
>
> **(d)** Arc length is $r\theta=3\cdot\tfrac{\pi}{3}=\pi$. The formula needs radians, which is why the angle is kept as $\tfrac{\pi}{3}$ and not converted to $60$.

> [!question] **Problem 4: Logs, exponents, summation**  
> A product is $P=10^3\cdot10^4\cdot10^5\cdot10^6$.  
> (a) Use an exponent law to write $P$ as one power of $10$.  
> (b) Compute $\log_{10}P$ by summing the individual logs, written as $\sum_{k=3}^{6}\log_{10}(10^k)$, using the closed form for $\sum_{k=1}^{n}k$.  
> (c) A student claims $\log_{10}(10^3+10^4)=3+4$. Test it.

> [!check]- Answer & Why
>
> **(a)** Multiplying powers with the same base adds exponents: $a^ma^n=a^{m+n}$. So $P=10^{3+4+5+6}=10^{18}$.
>
> **(b)** $\log_{10}(10^k)=k$, because the log undoes the exponential. So $\sum_{k=3}^{6}k$. There are $6-3+1=4$ terms. Closed form starting at $k=1$: $\sum_{k=1}^{6}k=\tfrac{6\cdot7}{2}=21$ and $\sum_{k=1}^{2}k=\tfrac{2\cdot3}{2}=3$, so the range sum is $21-3=18$ (check: $3+4+5+6=18$ ✓). This equals $\log_{10}(10^{18})=18$, matching (a). The log turned a long product into an easy sum.
>
> **(c)** $10^3+10^4=11000$, and $\log_{10}11000\approx4.04$, not $7$. The product law, $\log(MN)=\log M+\log N$, does not apply to a **sum**. The student's $3+4=7$ corresponds to the log of the *product* $10^3\cdot10^4=10^7$.

### Novel Transfer Challenge

> [!question] **Challenge: The game character's route**  
> In a simple game, a character starts at the origin at time $t=0$ and moves along a straight heading. Time is $t\ge0$ seconds, and the distance travelled in metres is $s(t)=t^2+2t$. The heading is the unit vector $\mathbf u=(\cos\tfrac{\pi}{4},\sin\tfrac{\pi}{4})$, so the position is $\mathbf p(t)=s(t)\,\mathbf u$.
>
> (a) Find the average speed from $t=1$ to $t=3$.  
> (b) At what time does the character reach a distance of $24$ m?  
> (c) Find the position at $t=3$.  
> (d) At $t=3$ the heading is turned counterclockwise by $\tfrac{\pi}{4}$ using a rotation matrix, and the character's $t=3$ distance is applied along the new heading from the origin. Find the new position.  
> (e) How far is the new position "along the original heading" (the shadow on $\mathbf u$)?

> [!check]- Answer & Why
>
> **(a)** The average speed is the slope of the secant over $[1,3]$. Here $s(1)=3$ and $s(3)=9+6=15$, so $\frac{15-3}{3-1}=6$ m/s. This describes the whole interval, not any instant. (Check: $s(2)=8$ lies between, so speeds are increasing.)
>
> **(b)** Solve $t^2+2t=24$, so $t^2+2t-24=0$. Factor with product $-24$ and sum $2$: $(t+6)(t-4)=0$. By zero-product, $t=-6$ or $t=4$. Only $t=4$ lies in the domain $t\ge0$, so the character reaches $24$ m at $t=4$ s. The $t=-6$ solution satisfies the equation but is outside the real-world domain. Check: $16+8=24$ ✓.
>
> **(c)** $\mathbf p(3)=15\,\mathbf u=\left(\tfrac{15\sqrt2}{2},\tfrac{15\sqrt2}{2}\right)\approx(10.6,10.6)$. This is a pipeline: $t\to s(t)\to s(t)\,\mathbf u$. The scalar output of the first stage scales the vector in the second.
>
> **(d)** Apply $R(\tfrac{\pi}{4})=\begin{pmatrix}\tfrac{\sqrt2}{2}&-\tfrac{\sqrt2}{2}\quad  \tfrac{\sqrt2}{2}&\tfrac{\sqrt2}{2}\end{pmatrix}$ to $\mathbf u=(\tfrac{\sqrt2}{2},\tfrac{\sqrt2}{2})$. The first entry is $\tfrac12-\tfrac12=0$ and the second is $\tfrac12+\tfrac12=1$, so the new heading is $(0,1)$. Rotating $\tfrac{\pi}{4}$ from $\tfrac{\pi}{4}$ gives $\tfrac{\pi}{2}$, which agrees. The new position is $15\cdot(0,1)=(0,15)$.
>
> **(e)** The shadow of $\mathbf p_{\text{new}}$ on $\mathbf u$ is $\mathbf p_{\text{new}}\cdot\mathbf u=0\cdot\tfrac{\sqrt2}{2}+15\cdot\tfrac{\sqrt2}{2}=\tfrac{15\sqrt2}{2}\approx10.6$ m. This equals $\lvert\mathbf p_{\text{new}}\rvert\cos\theta=15\cos\tfrac{\pi}{4}$, where $\tfrac{\pi}{4}$ is the angle between the two headings, confirming the dot-product angle formula. Because the angle is acute, the dot product is positive.
>
> **Why it works.** The route combines a function with a restricted domain, factoring and zero-product, secant slope, composition, rotation matrices, and the dot product. In each part, the check is that a rewrite or a step must still agree with a direct numeric test.
