## Three Dimensions and Beyond

### Advance Organizer

**Where you are.** Chapter 2 asks one question: *which points can I reach by scaling and adding the vectors I'm given?* So far you have answered it on a flat sheet of paper, using span, redundancy, basis, and coordinates. This unit takes those ideas off the page into a room, and then into spaces too big to draw.

**Two refreshers.**

- *Basis and coordinates (ch02.it03):* a basis is a set of non-redundant vectors whose span is the whole space, the number of vectors in it is the dimension, and coordinates relative to the standard unit vectors are just the components.
- *Component formula (ch01.it06):* in 2D, $\mathbf u\cdot\mathbf v = u_1v_1+u_2v_2$, and it equals $0$ exactly when the arrows are perpendicular.

**The problem this unit solves.** A point in a room needs three numbers. A record with five measurements needs five. Two questions follow:

1. Do the 2D rules for adding, scaling, length, and the dot product still work with more components?
2. In a room, what do spans look like, and when do three vectors fail to fill it?

**New terms, defined as they arrive.**

- An *n-component vector* is an ordered list of $n$ numbers. Here $n$ is a placeholder for "however many."
- A *line* or *plane* in 3D, in the sense used here, is the span of one or two vectors.
- *Length* and *dot product* in $n$ components extend the 2D formulas.

> [!question] Entry Prediction  
> In 2D, the length of $(x,y)$ is $\sqrt{x^2+y^2}$. Predict the length of the 3D vector $(2,3,6)$ before reading further. Which is most plausible, and why?  
> (a) $2+3+6=11$ (b) $\sqrt{2^2+3^2}+6$ (c) $\sqrt{2^2+3^2+6^2}$

> [!check]- Answer & Why  
> Choice (c), which gives $\sqrt{49}=7$.
>
> - Option (a) adds the three edge lengths. That is the length of a walk along the edges of a box, which is longer than the straight arrow from the corner to the tip.
> - Option (b) correctly finds the floor shadow $\sqrt{2^2+3^2}$, but then adds $6$ as if the height were along the same direction. The height is at a right angle to the floor, so a right triangle is needed, not a sum.
> - The next section shows that option (c) is the Pythagorean theorem applied twice.

### Concrete-to-Abstract Model

#### Step 1 (Concrete): the corner of a room

Stand in a corner of a room and call it the origin. Let $x$ run along one floor edge, $y$ along the other floor edge, and $z$ straight up. An arrow from the corner to a point $2$ m along, $3$ m across, and $6$ m up is the vector $(2,3,6)$.

Everything you did in 2D is still done one component at a time. Tip-to-tail addition and stretching an arrow still apply, and the component-wise derivation works exactly as before with one more slot.

| Operation | Example | Result |
| --- | --- | --- |
| Add | $(1,2,3)+(4,0,-1)$ | $(5,2,2)$ |
| Subtract | $(1,2,3)-(4,0,-1)$ | $(-3,2,4)$ |
| Scale | $2\,(1,2,3)$ | $(2,4,6)$ |

#### Step 2 (Representational): length as two right triangles

The diagram shows the vector $\mathbf v=(x,y,z)$ from the origin $O$ to its tip. Its shadow on the floor runs from $O$ to $(x,y,0)$. The height $z$ rises at a right angle to the floor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 290" width="100%" style="max-width:480px" role="img" aria-labelledby="svg3d-title">  
<title id="svg3d-title">(svg_diagram) Length of a 3D vector as two right triangles: floor shadow d, then height z</title>  
<polygon points="80,250 220,250 280,215 140,215" fill="currentColor" fill-opacity="0.07" stroke="currentColor" stroke-opacity="0.5" stroke-dasharray="4 3" />  
<line x1="80" y1="250" x2="280" y2="215" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="280" y1="215" x2="280" y2="65" stroke="currentColor" stroke-width="1.5" />  
<line x1="80" y1="250" x2="280" y2="65" stroke="currentColor" stroke-width="2.5" marker-end="url(#arr)" />  
<path d="M270 217 L270 207 L280 207" fill="none" stroke="currentColor" />  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="60" y="262">O</text>  
<text x="145" y="268">x</text>  
<text x="258" y="240">y</text>  
<text x="172" y="228">d</text>  
<text x="290" y="145">z</text>  
<text x="215" y="112" text-anchor="end">‖v‖</text>  
<text x="290" y="212">(x, y, 0)</text>  
<text x="290" y="62">tip (x, y, z)</text>  
</g>  
</svg>

*Reading the diagram:*

- The dashed floor shadow has length $d$ with $d^2=x^2+y^2$, from the Pythagorean theorem on the floor.
- The shadow and the vertical segment meet at a right angle, so the vector itself is the long side of a second right triangle: $\|\mathbf v\|^2=d^2+z^2$.

Substituting the first equation into the second gives

$$
\|\mathbf v\|=\sqrt{x^2+y^2+z^2}.
$$

For $(2,3,6)$ this is $\sqrt{4+9+36}=\sqrt{49}=7$, which confirms the entry prediction.

The 3D dot product uses the same component pattern as in 2D:

$$
\mathbf u\cdot\mathbf v=u_1v_1+u_2v_2+u_3v_3.
$$

Dotting a vector with itself gives $\mathbf v\cdot\mathbf v=x^2+y^2+z^2=\|\mathbf v\|^2$, so length and dot product are tied together just as in 2D.

#### Step 3 (Abstract): $n$ components

You cannot draw four or five perpendicular directions, but the pattern continues: one more component means one more term under the root.

| $n$ | Example vector | Length |
| --- | --- | --- |
| 2 | $(3,4)$ | $\sqrt{9+16}=5$ |
| 3 | $(2,3,6)$ | $\sqrt{4+9+36}=7$ |
| 4 | $(1,2,2,4)$ | $\sqrt{1+4+4+16}=5$ |
| 5 | $(3,0,4,0,12)$ | $\sqrt{9+16+144}=13$ |

In general, with the summation sign $\Sigma$:

$$
\|\mathbf v\|=\sqrt{\sum_{i=1}^{n}v_i^2},\qquad \mathbf u\cdot\mathbf v=\sum_{i=1}^{n}u_iv_i .
$$

**Definition versus consequence.**

- In 2D and 3D the length formula is a *consequence* of the Pythagorean theorem.
- For $n\ge 4$ there is no picture to derive it from, so it is a *definition* we adopt because it continues the pattern.
- Two things justify the choice. The identity $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$ still holds, and the cosine formula $\cos\theta=\dfrac{\mathbf u\cdot\mathbf v}{\|\mathbf u\|\|\mathbf v\|}$ can serve as the meaning of "angle." In particular, $\mathbf u\cdot\mathbf v=0$ is what "perpendicular" means in any dimension.

Normalizing also works the same way. Dividing $(1,2,2,4)$ by its length $5$ gives the unit vector $(\tfrac15,\tfrac25,\tfrac25,\tfrac45)$. This follows from the 2D normalization rule, since scaling by $\frac{1}{\|\mathbf v\|}$ gives length $1$.

**Invariant:** the rules you know (component-wise operations, length from squares, dot product from products) do not change with $n$. Only the number of terms changes.

#### Step 4: lines, planes, and span in 3D

Every span contains the origin, because you can choose all coefficients to be $0$. So in 3D the possible spans are:

- **A line through the origin:** the span of one nonzero vector. For example, the span of $(1,2,3)$ is every point $(t,2t,3t)$.
- **A plane through the origin:** the span of two vectors where neither is a multiple of the other. For example, the span of $(1,0,0)$ and $(0,1,0)$ is every point $(x,y,0)$, which is the floor.
- **All of 3D:** the span of three vectors when none of them is redundant. By the dimension fact from ch02.it03, $(1,0,0),(0,1,0),(0,0,1)$ is the standard example, since $(x,y,z)=x\,\mathbf e_1+y\,\mathbf e_2+z\,\mathbf e_3$.

```mermaid
flowchart LR
  A["1 nonzero vector"] --> L["span = line through origin"]
  B["2 vectors, neither a multiple of the other"] --> P["span = plane through origin"]
  C["2 vectors, one a multiple of the other"] --> L
  D["3 vectors, none buildable from the other two"] --> S["span = all of 3D"]
  E["3 vectors, one buildable from the other two"] --> F["span = plane or line, never all of 3D"]
```

A shifted plane such as $z=1$ is not a span, since it misses the origin.

#### Step 5: spotting redundancy by inspection

When the numbers are small you can often *see* that a vector is redundant:

| Look for | Example | What it tells you |
| --- | --- | --- |
| One vector is a multiple of another | $(2,4,6)=2\,(1,2,3)$ | The multiple adds nothing |
| One vector is a sum or combination of the others | $(1,1,0)=(1,0,0)+(0,1,0)$ | The sum adds nothing |
| Every vector has $0$ in the same slot | $(1,0,2),(0,0,5),(3,0,1)$ all have $y=0$ | Every combination has $y=0$, so the span is stuck in that coordinate plane |

These checks can *confirm* dependence when it is visible. Finding none of these patterns does not prove the vectors are independent. That needs more than a glance, and later units make it reliable.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: length and perpendicularity in 3D

*Question:* Find $\|\mathbf v\|$, $\|\mathbf w\|$, and $\mathbf v\cdot\mathbf w$ for $\mathbf v=(2,3,6)$ and $\mathbf w=(3,-6,2)$. Are they perpendicular?

1. **Length of $\mathbf v$.** $\sqrt{2^2+3^2+6^2}=\sqrt{49}=7$. We square first so that signs cannot cancel.
2. **Length of $\mathbf w$.** $\sqrt{3^2+(-6)^2+2^2}=\sqrt{9+36+4}=\sqrt{49}=7$. Squaring removes the minus sign on $-6$.
3. **Dot product.** $2(3)+3(-6)+6(2)=6-18+12=0$. Here signs *should* matter, because the positive and negative products compete.
4. **Conclusion.** The dot product is $0$, so $\mathbf v\perp\mathbf w$. Both have length $7$. Since $\cos\theta=\frac{0}{49}=0$, the angle is $90^\circ$.

#### Faded Example 1: the same moves in 4D

Let $\mathbf u=(1,2,2,4)$ and $\mathbf v=(2,1,-2,0)$. Step 1 is done for you: $\|\mathbf u\|=\sqrt{1+4+4+16}=5$.

> [!question] Your turn (faded step)  
> Finish the job: (a) find $\|\mathbf v\|$, (b) find $\mathbf u\cdot\mathbf v$, (c) decide whether $\mathbf u\perp\mathbf v$, and (d) write the unit vector in the direction of $\mathbf u$.

> [!check]- Answer & Why  
> (a) $\|\mathbf v\|=\sqrt{4+1+4+0}=3$. The zero component contributes nothing to a sum of squares.  
> (b) $\mathbf u\cdot\mathbf v=1(2)+2(1)+2(-2)+4(0)=2+2-4+0=0$.  
> (c) Yes. The dot product is $0$, and that is the definition of perpendicular in any dimension. No picture was needed.  
> (d) $\tfrac15\mathbf u=(\tfrac15,\tfrac25,\tfrac25,\tfrac45)$. Dividing by the length $5$ gives length $1$. As a check, $\tfrac1{25}+\tfrac4{25}+\tfrac4{25}+\tfrac{16}{25}=1$.

#### Worked Example 2: three nonzero vectors that do *not* fill 3D

*Question:* Describe the span of $\mathbf a=(1,0,0)$, $\mathbf b=(0,1,0)$, $\mathbf c=(1,1,0)$. Can $(0,0,5)$ be reached?

1. **Look for redundancy.** $\mathbf c=\mathbf a+\mathbf b$, so $\mathbf c$ is buildable from the other two and adds no new reach.
2. **Test the reachable points.** A general combination is $s\mathbf a+t\mathbf b+u\mathbf c=(s+u,\;t+u,\;0)$. The third component is always $0$ because every vector has $0$ there. Therefore a combination can never lift off the floor.
3. **Answer the target question.** $(0,0,5)$ has third component $5\neq 0$, so it cannot be reached.
4. **Describe the span.** It is the floor plane, all points $(x,y,0)$. This is the span of $\mathbf a$ and $\mathbf b$ alone.

#### Faded Example 2: find the redundancy yourself

Let $\mathbf a=(1,0,1)$, $\mathbf b=(0,1,1)$, $\mathbf c=(1,1,2)$.

> [!question] Your turn (faded step)  
> (a) Which vector is redundant, and why? (b) Show that every combination $s\mathbf a+t\mathbf b+u\mathbf c$ satisfies "third component $=$ first component $+$ second component." (c) Use that to show $(0,0,1)$ is unreachable.

> [!check]- Answer & Why  
> (a) $\mathbf c=\mathbf a+\mathbf b$, since $(1,0,1)+(0,1,1)=(1,1,2)$. So $\mathbf c$ is redundant.  
> (b) $s\mathbf a+t\mathbf b+u\mathbf c=(s+u,\;t+u,\;s+t+2u)$. The third entry equals $(s+u)+(t+u)$, which is the sum of the first two.  
> (c) For $(0,0,1)$ the first two components are $0$, so the third would have to be $0+0=0$, not $1$. It is unreachable. The span is the plane $z=x+y$, not all of 3D.  
> The method is the same as in Worked Example 2: find the redundancy, then use it to find a rule every reachable point obeys.

#### Misconception repair: "any three nonzero vectors span all of 3D"

**Why it is tempting.** In 2D, two non-parallel vectors fill the sheet, so it seems natural that *as many vectors as dimensions* is enough. The count matches the dimension, so it feels like the job is done.

**Why it is false.** The count is necessary but not sufficient. Worked Example 2 is a direct counterexample: $(1,0,0),(0,1,0),(1,1,0)$ are three nonzero vectors that span only the floor. An even starker one is $(1,2,3),(2,4,6),(-1,-2,-3)$. Each is a multiple of $(1,2,3)$, so the span is a single line.

**The repaired statement.** Three vectors fill 3D only if none of them is buildable from the other two. A basis needs the right number of vectors *and* no redundancy.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1 (explain the cause)  
> A classmate says, "$(1,0,0)$, $(0,1,0)$, $(5,7,0)$ are three nonzero vectors in 3D, so they span 3D." Explain precisely what is wrong. Name one point that cannot be reached and say what the span actually is.

> [!check]- Answer & Why  
> The third vector is $5(1,0,0)+7(0,1,0)$, so it is redundant. Every vector in the set has third component $0$, so every combination has third component $0$. For example, $(0,0,1)$ is unreachable. The span is the floor plane $\{(x,y,0)\}$. The claim fails because the *count* of vectors matched the dimension, but one vector added no new direction.

> [!question] Exit Check 2 (transfer to $n=5$)  
> Let $\mathbf u=(3,0,4,0,12)$ and $\mathbf w=(4,0,-3,0,0)$. Compute $\|\mathbf u\|$, $\|\mathbf w\|$, and $\mathbf u\cdot\mathbf w$. Are they perpendicular? Then write the unit vector in the direction of $\mathbf u$.

> [!check]- Answer & Why  
> $\|\mathbf u\|=\sqrt{9+0+16+0+144}=\sqrt{169}=13$ and $\|\mathbf w\|=\sqrt{16+0+9+0+0}=5$.  
> $\mathbf u\cdot\mathbf w=3(4)+0+4(-3)+0+12(0)=12-12=0$, so they are perpendicular, by the definition of perpendicular for any $n$.  
> The unit vector is $\tfrac1{13}\mathbf u=(\tfrac3{13},0,\tfrac4{13},0,\tfrac{12}{13})$.  
> Nothing about the method changed from 2D. There were just more terms, and zero components contributed nothing.

> [!question] Exit Check 3 (spot redundancy in 3D)  
> Consider $(1,2,0)$, $(0,0,1)$, $(2,4,5)$. By inspection, do they span 3D? If not, describe the span and give one unreachable point.

> [!check]- Answer & Why  
> No. $(2,4,5)=2(1,2,0)+5(0,0,1)$, so the third vector is redundant. The span of the other two is every point $s(1,2,0)+t(0,0,1)=(s,2s,t)$, which is the plane $y=2x$. Every reachable point has its second component equal to twice its first. So $(0,1,0)$ is unreachable, because $1\neq 2\cdot 0$. The redundancy here was not visible as a shared zero. It had to be spotted as a combination.

### Retention Anchors

**Core primitives**

- An $n$-component vector is a list $(v_1,\dots,v_n)$. Addition, subtraction, and scaling act one component at a time.
- $\|\mathbf v\|=\sqrt{v_1^2+\cdots+v_n^2}$ and $\mathbf u\cdot\mathbf v=u_1v_1+\cdots+u_nv_n$, with $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$.
- In 3D, spans through the origin are a line (one vector), a plane (two non-multiples), or everything (three non-redundant vectors).

**Causal edges**

- Pythagoras on the floor, then Pythagoras on the vertical triangle, gives the 3D length. One more component adds one more squared term.
- A redundant vector adds no new direction, so it cannot enlarge the span. This is why a redundancy caps the reach.
- A shared zero slot in every vector traps the span inside that coordinate plane.

**Boundary conditions**

- For $n\ge4$ the length formula is a definition, not a derivation from a picture. It is justified because it continues the pattern and keeps $\mathbf v\cdot\mathbf v=\|\mathbf v\|^2$.
- Spans always contain the origin. A shifted line or plane is not a span.
- Spotting a redundancy proves the vectors fall short. Not spotting one does not prove they succeed.

**Spiral links.** Length and unit vectors (ch01.it04) extended to $n$ terms. The component formula (ch01.it06) extended to $n$ products. Linear independence (ch02.it02) appears here as redundancy you can see by eye.

**Next.** ch02.it05 is the Unaided Reachability Workshop, where you practice these moves without worked scaffolds.
