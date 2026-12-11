## Quadratic Functions and Optimization

### Advance Organizer

**Where you are.** Chapter 12 studies how polynomial formulas behave when graphed. This first unit looks at the simplest bending polynomial, the **quadratic function** $f(x)=ax^2+bx+c$ with $a\neq 0$. Its graph is a U-shaped (or upside-down U-shaped) curve called a **parabola**.

**What you already have (one line each).**

- *Completing the square* (ch09.it01) rewrites $x^2+bx+c$ as a perfect square plus a constant.
- *The quadratic formula* (ch09.it02) came from completing the square on $ax^2+bx+c$ in general.
- *Transforming graphs* (ch11.it03): the graph of $f(x-h)+k$ is the graph of $f$ moved $h$ right and $k$ up. A negative factor in front reflects it.
- *Area* (ch10.it03): a rectangle's area is length times width.

**The problem this unit solves.** Many real questions ask for the *best* value: the largest area for a fixed amount of fence, or the lowest cost. You will learn to read the best value and its location directly from a formula, with no plotting and no guessing.

**Three ideas to introduce.**

- **Vertex form:** the way of writing a quadratic as $a(x-h)^2+k$.
- **Axis of symmetry:** the vertical line that cuts the parabola into two mirror-image halves.
- **Maximum or minimum:** the single highest or lowest output value the function ever reaches.

**Assumption for this unit:** all pens are rectangles with straight fences, and lengths are in meters.

> [!question] Entry Prediction  
> You have 40 m of fencing. You build a rectangular pen against a long straight wall, so the fence covers only three sides: two sides of width $x$ and one side parallel to the wall. As you make $x$ larger, starting from a tiny value, does the pen's area keep growing, keep shrinking, or do something else? Commit to a guess, and say roughly where the best width is.
>
> > [!check]- Answer & Why  
> > Something else: the area rises and then falls. A very narrow pen has almost no area. A very wide pen uses up the fence on its two sides, which leaves almost no length for the third side, so it also has almost no area. Somewhere in between the pen is best. The next section finds exactly where.

### Concrete-to-Abstract Model

**Step 1: a grounded case.** Let the width be $x$ meters. The two width sides use $2x$ m of fence, so the length parallel to the wall is $40-2x$. The length must be positive, so $40-2x>0$, which gives $x<20$. The width must be positive too. So the allowed widths are $0<x<20$.

$$
A(x)=x(40-2x)=-2x^2+40x
$$

Test a few widths by hand:

| width $x$ | length $40-2x$ | area $A$ |
| --- | --- | --- |
| 0 | 40 | 0 |
| 5 | 30 | 150 |
| 10 | 20 | 200 |
| 15 | 10 | 150 |
| 20 | 0 | 0 |

The areas rise to 200 and fall again, and they are mirror images around $x=10$: widths 5 and 15 give the same area, 150.

**Step 2: a structural picture.** Plotting those points gives a parabola:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 270" role="img" style="max-width:100%;height:auto;color:inherit">  
 <title>Pen area versus width, a downward parabola with vertex (10, 200) and axis x = 10 (svg_diagram)</title>  
 <line x1="30" y1="220" x2="335" y2="220" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="230" x2="40" y2="20" stroke="currentColor" stroke-width="1.5" />  
 <path d="M40,220 Q180,-140 320,220" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <line x1="180" y1="30" x2="180" y2="220" stroke="currentColor" stroke-width="1.2" stroke-dasharray="5 4" />  
 <circle cx="180" cy="40" r="4.5" fill="currentColor" />  
 <circle cx="110" cy="85" r="3.5" fill="currentColor" />  
 <circle cx="250" cy="85" r="3.5" fill="currentColor" />  
 <text x="190" y="36" font-size="12" fill="currentColor">vertex (10, 200) = maximum</text>  
 <text x="186" y="130" font-size="12" fill="currentColor">axis of symmetry: x = 10</text>  
 <text x="62" y="82" font-size="11" fill="currentColor">(5, 150)</text>  
 <text x="256" y="82" font-size="11" fill="currentColor">(15, 150)</text>  
 <text x="34" y="238" font-size="11" fill="currentColor">0</text>  
 <text x="312" y="238" font-size="11" fill="currentColor">20</text>  
 <text x="150" y="258" font-size="12" fill="currentColor">width x (m)</text>  
 <text x="46" y="16" font-size="12" fill="currentColor">area A (m²)</text>  
</svg>

The turning point at the top is the **vertex**. The dashed vertical line through it is the **axis of symmetry**. The height of the vertex, 200, is the **maximum**: no allowed width gives more area.

**Step 3: the abstract move.** Complete the square (ch09.it01) on $A(x)=-2x^2+40x$:

$$
A(x)=-2\,(x^2-20x)=-2\,(x^2-20x+100-100)=-2\,(x-10)^2+200
$$

This form, $a(x-h)^2+k$, is **vertex form**. Here $a=-2$, $h=10$, $k=200$.

**The invariant** (what is true for every quadratic):

$$
f(x)=a(x-h)^2+k\quad\Longrightarrow\quad \text{vertex }(h,k),\ \text{axis } x=h
$$

The reason is that $(x-h)^2\ge 0$ and equals $0$ only when $x=h$. At $x=h$ the squared part vanishes and $f(h)=k$. Moving away from $h$ in either direction by the same distance gives the same squared value, which is why the graph is symmetric about $x=h$.

```mermaid
graph TD
  F["f(x) = a(x − h)² + k"] --> H["h: value of x that makes the bracket 0"]
  F --> K["k: output at that x"]
  F --> A["a: sign and steepness"]
  H --> AX["axis of symmetry x = h"]
  H --> V["vertex (h, k)"]
  K --> V
  A -->|"a > 0"| MIN["opens up: k is the minimum"]
  A -->|"a < 0"| MAX["opens down: k is the maximum"]
  V --> MIN
  V --> MAX
```

**Connection to the quadratic formula.** Completing the square on the general $ax^2+bx+c$ gives

$$
ax^2+bx+c=a\left(x+\frac{b}{2a}\right)^2+\left(c-\frac{b^2}{4a}\right)
$$

So $h=-\dfrac{b}{2a}$ and $k=c-\dfrac{b^2}{4a}=-\dfrac{b^2-4ac}{4a}$. The numerator is minus the discriminant. The two solutions of $ax^2+bx+c=0$ are $\dfrac{-b\pm\sqrt{b^2-4ac}}{2a}$, which sit the same distance on either side of $-\dfrac{b}{2a}$. That is the axis of symmetry again.

> [!question] Quick Prediction Check  
> For $f(x)=x^2-6x+5$, use $h=-\dfrac{b}{2a}$ to find the axis of symmetry before doing any completing of the square. What do you get?
>
> > [!check]- Answer & Why  
> > $h=-\dfrac{-6}{2(1)}=3$, so the axis is $x=3$. The formula is just the "$x$-value that makes the bracket zero" from completing the square, done once in general so you don't repeat it each time.

### Worked → Faded Practice + Misconception Repair

**Worked example: rewrite and read.** Rewrite $f(x)=x^2-6x+5$ in vertex form and describe its graph.

| Step | Work | Reason |
| --- | --- | --- |
| 1 | $f(x)=(x^2-6x)+5$ | Group the terms containing $x$. |
| 2 | $x^2-6x+9-9+5$ | Add and subtract $\left(\tfrac{-6}{2}\right)^2=9$. This adds $0$, so the function is unchanged. |
| 3 | $(x-3)^2-9+5$ | $x^2-6x+9$ is the square of $x-3$. |
| 4 | $f(x)=(x-3)^2-4$ | Combine the constants. This is vertex form: $a=1$, $h=3$, $k=-4$. |

**Reading it.** The vertex is $(3,-4)$ and the axis is $x=3$. Since $a=1>0$, the parabola opens upward and $-4$ is the **minimum**. *Check by substitution:* $f(3)=9-18+5=-4$ ✓. Because $(x-3)^2=4$ gives $x=1$ or $x=5$, the graph crosses the $x$-axis at $1$ and $5$, which are 2 units on each side of the axis $x=3$.

**Faded example 1.** Rewrite $g(x)=-x^2+4x+1$ in vertex form. The first steps are done. You finish.

> $g(x)=-(x^2-4x)+1$. *(Factored $-1$ out of the two $x$-terms.)*

> [!question] Your step  
> Complete the square inside the bracket, then multiply out the outside factor to get vertex form. State the vertex and whether it is a maximum or minimum.
>
> > [!check]- Answer & Why  
> > Inside the bracket add and subtract $\left(\tfrac{-4}{2}\right)^2=4$: $-(x^2-4x+4-4)+1=-\big((x-2)^2-4\big)+1$. The $-4$ sits *inside* a bracket with a $-1$ in front, so it comes out as $+4$: $-(x-2)^2+4+1=-(x-2)^2+5$. The vertex is $(2,5)$. Since $a=-1<0$ the parabola opens downward, so $5$ is a **maximum**. Check: $g(2)=-4+8+1=5$ ✓.

**Faded example 2: optimization with fewer hints.** A rectangular pen has a divider parallel to its width, so the fence is 3 pieces of width $w$ and 2 pieces of length $L$, with no wall. You have 60 m of fence: $3w+2L=60$.

> Solving for the length: $L=30-1.5w$. So $A(w)=w(30-1.5w)=-1.5w^2+30w$.

> [!question] Your step  
> Find the width that maximizes the area, the maximum area, and the length. Verify that your dimensions use exactly 60 m of fence.
>
> > [!check]- Answer & Why  
> > Factor $-1.5$ from the $w$-terms: $-1.5(w^2-20w)$. Add and subtract $100$ inside: $-1.5(w^2-20w+100-100)=-1.5(w-10)^2+150$. The vertex is $(10,150)$ and $a=-1.5<0$, so the maximum area is $150\text{ m}^2$ at $w=10$ m. Then $L=30-1.5(10)=15$ m. *Check:* $3(10)+2(15)=60$ ✓ and $10\times15=150$ ✓. The allowed widths are $0<w<20$ (so that $L>0$), and $w=10$ is inside, so the vertex is a legitimate answer.

**Misconception repair.** A common error is to read $(x+3)^2$ as having its vertex at $x=3$.

> [!question] Test the claim  
> A student says the parabola $y=(x+3)^2-2$ has vertex $(3,-2)$. Compute $y$ at $x=3$ and at $x=-3$. Which is lower? What value of $h$ does vertex form actually give?
>
> > [!check]- Answer & Why  
> > At $x=3$: $y=(6)^2-2=34$. At $x=-3$: $y=0^2-2=-2$. The lowest output occurs at $x=-3$, so the vertex is $(-3,-2)$. The reason is that vertex form is written $(x-h)^2$, with a *minus*. Rewrite $x+3=x-(-3)$, so $h=-3$. This matches the shift rule from ch11.it03: replacing $x$ by $x-h$ moves the graph $h$ units *right*, so $x+3$ moves it 3 units *left*. The vertex is where the bracket equals $0$, and $x+3=0$ means $x=-3$. Always ask, "which $x$ makes the bracket zero?" instead of copying the sign you see.

### Exit Check (Production & Transfer)

> [!question] Explain  
> Using vertex form $f(x)=a(x-h)^2+k$, explain in your own words why $k$ is the *maximum* when $a<0$ and the *minimum* when $a>0$.
>
> > [!check]- Answer & Why  
> > The squared bracket $(x-h)^2$ is never negative and is $0$ exactly at $x=h$. If $a>0$, then $a(x-h)^2\ge 0$, so $f(x)\ge k$ everywhere, and $f(h)=k$ is reached: the lowest output, a minimum. If $a<0$, multiplying by a negative number reverses the order (ch: order-reversing under negative factors), so $a(x-h)^2\le 0$, giving $f(x)\le k$, and $k$ is the highest output, a maximum. The sign of $a$ decides which side of $k$ the other outputs fall on.

> [!question] Apply (novel situation)  
> You have 100 m of fencing for a rectangular pen with a long wall along one side, so you fence three sides. Let $x$ be the width of each of the two sides perpendicular to the wall.
>
> **(a)** Write the area as a function of $x$, state the allowed values of $x$, and find the dimensions and maximum area.
>
> **(b)** Now the wall is only 30 m long, so the side parallel to the wall cannot exceed 30 m. What are the best dimensions and the maximum area now?
>
> > [!check]- Answer & Why  
> > **(a)** The length is $100-2x$, which must be positive, so $0<x<50$. $A(x)=x(100-2x)=-2x^2+100x=-2(x^2-50x)=-2(x-25)^2+1250$. The vertex is $(25,1250)$ and $a<0$, so the maximum area is $1250\text{ m}^2$ at $x=25$ m with length $100-50=50$ m. Check: $2(25)+50=100$ ✓.
> >
> > **(b)** The length rule is now $100-2x\le 30$, which gives $x\ge 35$. So the allowed widths are $35\le x<50$. The vertex at $x=25$ is *outside* this interval, so the unrestricted maximum is not available. For $x>25$ the parabola is moving away from its vertex and is decreasing (since $a<0$), so on $[35,50)$ the largest area is at the left end, $x=35$. Then the length is $100-70=30$ m and $A=35\times30=1050\text{ m}^2$. Lesson: a vertex is the best value of the formula, but the best value of the *situation* must be an allowed input.

### Retention Anchors

**Core primitives**

- Vertex form: $f(x)=a(x-h)^2+k$.
- Vertex $=(h,k)$. Axis of symmetry: the line $x=h$.
- Maximum or minimum: $k$ is the extreme output. It is a minimum if $a>0$ and a maximum if $a<0$.
- From standard form: $h=-\dfrac{b}{2a}$, then $k=f(h)$.

**Causal edges**

- Completing the square turns standard form into vertex form, because it exposes the one place where the squared part is $0$.
- $(x-h)^2$ is non-negative, so the sign of $a$ decides whether $k$ is a floor or a ceiling.
- Inputs equally far from $h$ give equal outputs, which creates the mirror symmetry and places the two $x$-intercepts (when they exist) equally on either side of the axis.
- An area optimization works by writing area as a one-variable quadratic. Eliminate the other dimension using the fence total, then read the vertex.

**Boundary conditions**

- The $h$ in vertex form comes with a minus sign: $(x+3)^2$ means $h=-3$.
- When factoring $a$ out before completing the square, the constant you add inside the bracket must be multiplied by $a$ when you bring it out.
- The vertex answers the real problem only if $h$ lies in the allowed domain. Otherwise check the nearest allowed endpoint.
- Always verify by substituting back: $f(h)$ should equal $k$, and the dimensions should use exactly the available fence.

**Next:** ch12.it02 extends these graph-reading skills to higher-degree polynomial graphs.
