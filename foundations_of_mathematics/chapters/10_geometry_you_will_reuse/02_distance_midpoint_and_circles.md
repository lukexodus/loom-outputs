## Distance, Midpoint, and Circles

### Advance Organizer

**Where this sits.** This unit joins geometry to algebra: you will turn pictures of lengths into equations you can rearrange and solve.

**What you bring**

- **Pythagorean theorem:** in a right triangle, the two sides forming the right angle (the **legs**, $a$ and $b$) and the side opposite it (the **hypotenuse**, $c$) satisfy $a^2+b^2=c^2$.
- **Coordinate plane:** the point $(x,y)$ is located by its horizontal position $x$ and vertical position $y$, and a graph is the set of all points that make an equation true.
- **Simplifying radicals:** you can pull perfect squares out of a product, as in $\sqrt{50}=\sqrt{25\cdot 2}=5\sqrt2$.

**The problem solved.** Given only coordinates, and no ruler, you will find how far apart two points are, which point is halfway between them, and which equation describes all points at one fixed distance from a center.

**Two pieces of notation.** A **segment** is the straight piece joining two points, called its **endpoints**. In $x_1$ and $x_2$, the small lowered numbers are name tags ("first $x$", "second $x$"), not powers.

Throughout, both axes use the same unit of length.

> [!question] Entry Prediction  
> How long is the straight segment from $A=(1,2)$ to $B=(7,10)$: is it $14$, $10$, or something else? Write down your choice and one sentence saying why.

> [!check]- Answer & Why  
> It is $10$. You move $6$ across and $8$ up, but the straight segment cuts the corner. The number $14$ is the length of the two-part path (across, then up). The straight segment is the hypotenuse: $\sqrt{6^2+8^2}=\sqrt{100}=10$.

### Concrete-to-Abstract Model

#### Distance: start with a walk

Picture a city grid. To get from $A$ to $B$, you walk $6$ blocks east and then $8$ blocks north. A string stretched directly from $A$ to $B$ closes off a right triangle with your path.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 320" width="360" style="max-width:100%;height:auto" role="img" fill="none" stroke="currentColor" font-size="13">  
<title>Right triangle behind the distance between two points (svg_diagram)</title>  
<path d="M40 300H270M40 300V15" stroke-width="1" opacity="0.4" />  
<path d="M66 248H222V40Z" stroke-width="2" />  
<path d="M210 248V236H222" stroke-width="1" />  
<g fill="currentColor" stroke="none">  
<circle cx="66" cy="248" r="4" /><circle cx="222" cy="248" r="4" /><circle cx="222" cy="40" r="4" />  
<text x="44" y="268">A (1, 2)</text><text x="228" y="268">C (7, 2)</text><text x="230" y="40">B (7, 10)</text>  
<text x="146" y="268" text-anchor="middle">7 − 1 = 6</text><text x="230" y="148">10 − 2 = 8</text><text x="134" y="140" text-anchor="end">d</text>  
<text x="275" y="304">x</text><text x="36" y="12">y</text>  
</g>  
</svg>

*Figure 1: the corner point $C$ turns a slanted distance into one horizontal and one vertical distance (svg_diagram).*

Now replace the numbers with any two points $P=(x_1,y_1)$ and $Q=(x_2,y_2)$. The corner is $(x_2,y_1)$, and $d$ stands for the distance from $P$ to $Q$.

| Line | Reason |
| --- | --- |
| Horizontal leg $=\lvert x_2-x_1\rvert$ | distance between two positions on a number line |
| Vertical leg $=\lvert y_2-y_1\rvert$ | same idea, measured vertically |
| $d^2=\lvert x_2-x_1\rvert^2+\lvert y_2-y_1\rvert^2$ | Pythagorean theorem |
| $d^2=(x_2-x_1)^2+(y_2-y_1)^2$ | a number and its opposite have the same square |
| $d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$ | a distance cannot be negative, so take the principal root |

The last line is the **distance formula**. Swapping $P$ and $Q$ changes only the signs of the differences, and squaring removes those signs.

If the points are level or stacked vertically, there is no triangle. The formula still works: one difference is $0$, and the root of the remaining square is the absolute value of the other difference.

#### Midpoint: go halfway in each direction

The **midpoint** is the point on a segment that is equally far from both endpoints. On a number line, to get halfway from $3$ to $11$, start at $3$ and travel half of the gap: $3+\frac{11-3}{2}=7$.

For any two positions:

$$
x_1+\frac{x_2-x_1}{2}=\frac{2x_1+x_2-x_1}{2}=\frac{x_1+x_2}{2}
$$

Doing this in both directions gives the **midpoint formula**:

$$
M=\left(\frac{x_1+x_2}{2},\ \frac{y_1+y_2}{2}\right)
$$

**Why is this the midpoint of the slanted segment?** Let $u=x_2-x_1$ and $v=y_2-y_1$.

- **Equally far:** going from $P$ to $M$ changes the position by $\frac u2$ across and $\frac v2$ up. Going from $M$ to $Q$ makes exactly the same changes, so the two distances match.
- **On the segment:** if $u\neq0$, the slope from $P$ to $M$ is $\frac{v/2}{u/2}=\frac vu$, the same as the slope from $P$ to $Q$. If $u=0$, all three points share one $x$-coordinate. Since $M$ is also halfway in each direction, it lies between $P$ and $Q$.

Both conditions matter. The point $(2,5)$ is equally far from $(0,0)$ and $(4,0)$, but it is not on the segment joining them.

#### Circle: hold the distance fixed

Pin one end of a string, tie a pencil to the other, and draw while keeping the string tight. The result is a **circle**: all points at one fixed distance from one fixed point. The fixed point is the **center**, and the fixed distance is the **radius**, $r$.

Put the pin at $(3,2)$ with a string of length $5$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 320" width="360" style="max-width:100%;height:auto" role="img" fill="none" stroke="currentColor" font-size="13">  
<title>Right triangle inside a circle with center (3, 2) and radius 5 (svg_diagram)</title>  
<path d="M20 220H340M90 310V12" stroke-width="1" opacity="0.4" />  
<circle cx="174" cy="164" r="140" stroke-width="1.5" />  
<path d="M174 164H258V52Z" stroke-width="2" />  
<path d="M246 164V152H258" stroke-width="1" />  
<g fill="currentColor" stroke="none">  
<circle cx="174" cy="164" r="4" /><circle cx="258" cy="52" r="4" />  
<text x="150" y="183" text-anchor="middle">(3, 2)</text><text x="264" y="46">(6, 6)</text>  
<text x="218" y="183" text-anchor="middle">6 − 3 = 3</text><text x="264" y="112">6 − 2 = 4</text><text x="208" y="100" text-anchor="end">r = 5</text>  
<text x="344" y="224">x</text><text x="86" y="10">y</text>  
</g>  
</svg>

*Figure 2: every point on the circle is the far end of a hypotenuse of length $5$ (svg_diagram).*

A point $(x,y)$ is on this circle exactly when its distance from $(3,2)$ is $5$:

$$
\sqrt{(x-3)^2+(y-2)^2}=5 \iff (x-3)^2+(y-2)^2=25
$$

Squaring can create false solutions in general. Here it is **reversible**, because both sides are never negative, and two nonnegative numbers with equal squares are equal.

For center $(h,k)$ and radius $r>0$, the same argument gives the **circle equation**:

$$
(x-h)^2+(y-k)^2=r^2
$$

**The invariant** (the thing that stays true): the left side is always the *squared distance from the center*.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: distance and midpoint

Take $P=(-3,4)$ and $Q=(3,-2)$.

| Step | Why this step |
| --- | --- |
| $u=3-(-3)=6$ | horizontal change, with parentheses protecting the negative |
| $v=-2-4=-6$ | vertical change, in the same order ($Q$ minus $P$) |
| $d=\sqrt{6^2+(-6)^2}=\sqrt{72}$ | right triangle with legs $6$ and $6$ |
| $d=\sqrt{36\cdot2}=6\sqrt2$ | extract the perfect square factor |
| $M=\left(\frac{-3+3}{2},\frac{4+(-2)}{2}\right)=(0,1)$ | halfway in each direction |
| $PM=\sqrt{3^2+(-3)^2}=3\sqrt2$ | check: this is half of $6\sqrt2$ |

> [!question] Faded Step 1  
> For $P=(2,-5)$ and $Q=(-4,-1)$, complete each line and give a reason.
>
> 1. $u=$ ____ and $v=$ ____
> 2. d=\sqrt{\text{____}}= ____ (simplified)
> 3. $M=$ ____

> [!check]- Answer & Why
>
> 1. $u=-4-2=-6$ and $v=-1-(-5)=4$. Subtract in the same order for both. The signs record direction.
> 2. $d=\sqrt{36+16}=\sqrt{52}=\sqrt{4\cdot13}=2\sqrt{13}$. The legs have lengths $6$ and $4$, and $4$ is a perfect square factor of $52$.
> 3. $M=\left(\frac{2+(-4)}{2},\frac{-5+(-1)}{2}\right)=(-1,-3)$. A midpoint **adds** coordinates, while a distance **subtracts** them.

#### Repair 1: "$\sqrt{a^2+b^2}=a+b$"

**This is false in general.** With $a=6$ and $b=8$, the left side is $10$ and the right side is $14$.

The reason is visible when you square the proposed answer:

$$
(a+b)^2=a^2+2ab+b^2
$$

It contains an extra $2ab$. For lengths ($a,b\ge0$), the two sides agree only when $a=0$ or $b=0$, which means the triangle has collapsed.

A square root splits over **factors**, as in $\sqrt{36\cdot2}=\sqrt{36}\sqrt2$. It does not split over **added terms**.

#### Repair 2: reading the center

> [!question] Predict  
> What are the center and radius of $(x-2)^2+(y+1)^2=9$?

> [!check]- Answer & Why  
> The center is $(2,-1)$ and the radius is $3$.
>
> The pattern subtracts the center's coordinates. Since $y+1=y-(-1)$, we have $k=-1$. The right side is $r^2=9$, so $r=3$.
>
> **Why $(-2,1)$ fails:** the points $(5,-1)$ and $(2,2)$ both satisfy the equation. From $(-2,1)$, their distances are $\sqrt{53}$ and $\sqrt{17}$, which are unequal, so $(-2,1)$ cannot be the center. From $(2,-1)$, both distances are $3$.

A quick test: the center is the pair that makes **both squared parts zero**.

#### Worked Example 2: uncovering a hidden circle

Find the center and radius of $x^2+y^2-6x+4y-12=0$.

| Step | Why this step |
| --- | --- |
| $(x^2-6x)+(y^2+4y)=12$ | group each letter and add $12$ to both sides |
| $(x^2-6x+9)+(y^2+4y+4)=12+9+4$ | complete both squares, adding the same amounts to both sides |
| $(x-3)^2+(y+2)^2=25$ | factor the perfect squares |
| center $(3,-2)$, radius $5$ | match $(x-h)^2+(y-k)^2=r^2$ |

> [!question] Faded Step 2  
> A circle has center $(1,-2)$ and passes through $(5,1)$.
>
> 1. r^2=(5-\text{__})^2+(1-\text{__})^2= ____
> 2. Equation: ____
> 3. Is $(-2,2)$ on this circle? Justify.

> [!check]- Answer & Why
>
> 1. $r^2=(5-1)^2+(1-(-2))^2=16+9=25$. The radius is the distance from the center to any point on the circle.
> 2. $(x-1)^2+(y+2)^2=25$. The right side is $r^2$, which you already have.
> 3. Yes: $(-2-1)^2+(2+2)^2=9+16=25$. A point is on the graph exactly when it makes the equation true.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without quoting the circle equation as a memorized rule, explain where $(x-h)^2+(y-k)^2=r^2$ comes from. Why does squaring lose or add no points here?

> [!check]- Answer & Why  
> A point $(x,y)$ is on the circle when its distance from $(h,k)$ is $r$. The horizontal and vertical separations, $\lvert x-h\rvert$ and $\lvert y-k\rvert$, are the legs of a right triangle with hypotenuse $r$. The Pythagorean theorem gives the equation, and it still holds when one leg has length zero.
>
> Squaring is reversible here because both the distance and $r$ are nonnegative. Taking principal roots recovers distance $=r$.

> [!question] 2. Transfer  
> A **diameter** is a segment through the center with both endpoints on the circle. One circle has a diameter from $(-2,1)$ to $(4,9)$.
>
> 1. Find the circle's equation.
> 2. Is $(5,4)$ inside the circle, on it, or outside it?

> [!check]- Answer & Why  
> **Center:** the center is halfway along a diameter, so it is $\left(\frac{-2+4}{2},\frac{1+9}{2}\right)=(1,5)$.
>
> **Radius:** the diameter's length is $\sqrt{6^2+8^2}=10$. The radius is half of that, $5$.
>
> **Equation:** $(x-1)^2+(y-5)^2=25$.
>
> **The point:** $(5-1)^2+(4-5)^2=17$. Since $17<25$, its distance from the center, $\sqrt{17}$, is less than $5$. The point is **inside**. The left side measures squared distance even for points that are not on the circle.

### Retention Anchors

**Structure**

```mermaid
flowchart TD
    A["Two points"] --> B["Horizontal and vertical changes"]
    B --> C["Right triangle"]
    C -->|"Pythagorean theorem"| D["Distance formula"]
    D -->|"fix the distance at r from one center"| E["Circle equation"]
    B -->|"travel half of each change"| F["Midpoint formula"]
```

**Core primitives**

- **Distance:** subtract, square, add, then take the root.
- **Midpoint:** add matching coordinates, then divide each sum by $2$.
- **Circle:** squared distance from the center equals the squared radius.

**Causal edges**

- A right angle between the horizontal and vertical legs is what permits the Pythagorean theorem.
- Squaring removes the effect of direction, so the order of the two points does not affect distance.
- The minus signs in $(x-h)$ and $(y-k)$ come from measuring a change from the center.

**Boundary conditions for $(x-h)^2+(y-k)^2=c$**

| Value of $c$ | Graph |
| --- | --- |
| $c>0$ | circle with radius $\sqrt c$ |
| $c=0$ | the single point $(h,k)$ |
| $c<0$ | no points, since a sum of squares cannot be negative |
