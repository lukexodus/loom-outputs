## Inclines and Tilted Axes

### Advance Organizer

**Goal.** For an object on a ramp, you will build the force picture yourself, find how hard the surface pushes, and find how fast the object speeds up.

**Two refreshers.**

- **Triangles:** in a right triangle with angle $\theta$, $\sin\theta$ = opposite ÷ longest side and $\cos\theta$ = adjacent ÷ longest side, and similar triangles share these ratios.
- **Weight and normal force:** weight $mg$ is Earth's pull, straight down, while the normal force $N$ is a surface's push, *perpendicular* to that surface, with a size you solve for from $\Sigma F = ma$.

**New words.**

- An **incline** is a flat, tilted surface, such as a ramp.
- $\theta$ ("theta") is the name used here for the ramp's angle above the horizontal.
- A **smooth** (frictionless) surface is perfectly slippery. It can push straight out from itself but not along itself.

**Use this procedure when** an object stays in contact with a flat incline. In this unit every surface is smooth, air resistance is ignored, the object is treated as a point, and $g = 9.8\ \text{m/s}^2$.

> [!question] Entry Prediction  
> A 10 kg crate slides down a smooth board. You make the board steeper and steeper until it is vertical.
>
> 1. Does the board's push on the crate get bigger, stay the same, or get smaller?
> 2. While the crate slides, how many forces act on it?

> [!check]- Answer & Why
>
> 1. **It gets smaller**, from 98 N when flat to zero when vertical. A vertical board is only *beside* the falling crate, so the crate does not press into it.
> 2. **Two:** Earth's pull and the board's push. Sliding downhill does not need a third "downhill force". Part of the weight already points that way.

---

### Conceptual Why + Worked Example

#### The concrete case

A 10 kg crate is released from rest at the top of a smooth ramp. The ramp rises 3 m over a horizontal run of 4 m, so its surface is 5 m long. This gives $\sin\theta = 3/5 = 0.6$ and $\cos\theta = 4/5 = 0.8$ (so $\theta \approx 36.9^\circ$).

Find the surface's push, the acceleration, and the speed at the bottom.

#### Why tilt the axes?

The crate neither sinks into the ramp nor lifts off it. Its velocity and acceleration therefore lie **along the surface**.

So choose one axis along the surface and the other perpendicular to it. The acceleration on the perpendicular axis is then exactly zero.

This choice of a new pair of perpendicular reference directions is called a **change of basis**. The force arrows stay the same. Only the numbers used to describe them change, as with the vector components you built earlier.

**Figure 1 (svg_diagram): solid arrows are the real forces, and dashed arrows are the two pieces of the weight**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 375" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Forces on a crate on a 3-4-5 incline (svg_diagram)</title>  
<path d="M60 40L60 340L460 340Z" fill="none" stroke="currentColor" stroke-width="2" />  
<polygon points="208,151 264,193 294,153 238,111" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="251" y1="152" x2="251" y2="302" stroke="`#e8590c`" stroke-width="3" marker-end="url(#u19w)" />  
<line x1="251" y1="152" x2="323" y2="206" stroke="`#e8590c`" stroke-width="2.5" stroke-dasharray="7 4" marker-end="url(#u19w)" />  
<line x1="251" y1="152" x2="179" y2="248" stroke="`#e8590c`" stroke-width="2.5" stroke-dasharray="7 4" marker-end="url(#u19w)" />  
<path d="M323 206L251 302L179 248" fill="none" stroke="`#868e96`" stroke-dasharray="3 4" />  
<line x1="251" y1="152" x2="323" y2="56" stroke="`#1c7ed6`" stroke-width="3" marker-end="url(#u19n)" />  
<path d="M400 340A60 60 0 0 1 412 304" fill="none" stroke="currentColor" />  
<path d="M251 192A40 40 0 0 1 227 184" fill="none" stroke="currentColor" />  
<line x1="440" y1="90" x2="488" y2="126" stroke="`#868e96`" stroke-width="2" marker-end="url(#u19a)" />  
<line x1="440" y1="90" x2="476" y2="42" stroke="`#868e96`" stroke-width="2" marker-end="url(#u19a)" />  
<g fill="currentColor">  
<text x="383" y="330">θ</text>  
<text x="232" y="206">θ</text>  
<text x="330" y="52">N = 78.4 N</text>  
<text x="259" y="316">mg = 98 N</text>  
<text x="329" y="208">mg sin θ = 58.8 N</text>  
<text x="172" y="265" text-anchor="end">mg cos θ = 78.4 N</text>  
<text x="482" y="40">+y out of surface</text>  
<text x="482" y="143">+x down slope</text>  
<text x="68" y="200">rise 3 m</text>  
<text x="240" y="360">run 4 m</text>  
<text x="386" y="272">surface 5 m</text>  
</g>  
</svg>

#### Where does θ sit in the force triangle?

The horizontal line and the slope line have angle $\theta$ between them. Turn **both** lines by 90° and the angle between them does not change.

- The horizontal line becomes the vertical line, which is the direction of the weight.
- The slope line becomes the line perpendicular to the surface.

So the angle between the weight and the "into the surface" direction is also $\theta$. The weight triangle is therefore similar to the ramp triangle:

| Ramp triangle | Weight triangle | Ratio |
| --- | --- | --- |
| Surface, 5 m (longest side) | $mg$ (longest side) | 1 |
| Rise, 3 m (opposite $\theta$) | Piece **along** the slope | $\sin\theta$ |
| Run, 4 m (adjacent to $\theta$) | Piece **into** the surface | $\cos\theta$ |

This gives $mg\sin\theta$ along the slope and $mg\cos\theta$ into the surface. You can rebuild both from the drawing each time.

#### The procedure

```mermaid
flowchart TD
  A["1. Isolate the object"] --> B["2. List each force and the agent causing it"]
  B --> C["3. Set x along the slope, y perpendicular to it"]
  C --> D["4. Draw the weight triangle and place theta"]
  D --> E{"Is the ramp itself accelerating?"}
  E -- "No" --> F["Perpendicular acceleration is zero"]
  E -- "Yes" --> G["Find the perpendicular part of the acceleration"]
  F --> H["5. Write net force = ma on each axis"]
  G --> H
  H --> I["6. Check units, 0 degrees, 90 degrees"]
```

#### Annotated solution

**Steps 1 and 2: isolate and list.** Earth pulls the crate down with $mg = 10 \times 9.8 = 98$ N. The ramp pushes perpendicular to its surface with an unknown $N$. (Italic $N$ is the force's name, and upright N means newtons.)

**Step 3: choose axes.** $+x$ points down the slope and $+y$ points out of the surface. *Why:* this makes $a_y = 0$.

**Step 4: split the weight.** *Why:* the weight is the only force not already lined up with an axis.

$$
W_x = +98(0.6) = 58.8\ \text{N} \qquad W_y = -98(0.8) = -78.4\ \text{N}
$$

The minus sign means "into the surface".

**Step 5: apply $\Sigma F = ma$ on each axis.**

$$
x:\quad 58.8 = 10\,a_x \;\Rightarrow\; a_x = 5.88\ \text{m/s}^2
$$

$$
y:\quad N - 78.4 = 10(0) \;\Rightarrow\; N = 78.4\ \text{N}
$$

A bathroom scale lying flat on the ramp under the crate would read this 78.4 N of push, not 98 N.

**Speed at the bottom.** The acceleration is constant and the crate starts from rest:

$$
v^2 = 2a_x\,\Delta x = 2(5.88)(5) = 58.8 \;\Rightarrow\; v \approx 7.67\ \text{m/s}
$$

In symbols, step 5 says $a_x = g\sin\theta$ and $N = mg\cos\theta$. Mass cancels out of the acceleration.

#### Step 6: check the limits

A **limit check** means testing a formula at extreme cases where you already know the answer.

| Angle | Physical situation | $a_x = g\sin\theta$ | $N = mg\cos\theta$ |
| --- | --- | --- | --- |
| $0^\circ$ | Flat floor | 0, so no speeding up ✓ | $mg$, the floor carries all the weight ✓ |
| $90^\circ$ | Vertical wall beside the crate | $g$, free fall ✓ | 0, no pressing ✓ |

If you had swapped sine and cosine, a flat floor would give $a_x = g$. That is clearly wrong, so the check catches the swap.

#### Check that nothing was added or lost

In ground coordinates (right, up), an arrow of length 1 pointing down the slope is $(0.8, -0.6)$. One pointing out of the surface is $(0.6, 0.8)$. Add the two pieces of the weight:

$$
58.8\,(0.8,\,-0.6) + (-78.4)\,(0.6,\,0.8) = (0,\,-98)
$$

The result is exactly the original weight. The two pieces **replace** $mg$.

#### What if you keep horizontal and vertical axes?

The physics still works, with $+x$ to the right and $+y$ up:

$$
x:\; 0.6N = 10a(0.8) \qquad y:\; 0.8N - 98 = -10a(0.6)
$$

Substitution gives the same $a = 5.88\ \text{m/s}^2$ and $N = 78.4$ N. However, both unknowns are now tangled together in both equations. Tilted axes give one unknown per equation.

---

### Faded Example

> [!question] Complete the solution  
> A 26 kg crate is released from rest on a smooth ramp that **rises to the right**: rise 5 m, run 12 m, surface 13 m.
>
> **Given.** The weight is $26 \times 9.8 = 254.8$ N. Take $+x$ down the slope (down and to the left) and $+y$ out of the surface (up and to the left).
>
> **Your turn.** Sketch the two triangles, then fill in the blanks.
>
> 1. Along slope: $W_x = 254.8 \times$ ____ $=$ ____
> 2. Into surface: $W_y = -254.8 \times$ ____ $=$ ____
> 3. $x$ equation: ____ $= 26\,a_x$
> 4. $y$ equation: $N -$ ____ $=$ ____
> 5. $a_x =$ ____, $N =$ ____, speed after sliding 13 m $=$ ____

> [!check]- Answer & Why
>
> 1. $254.8 \times \frac{5}{13} = 98$ N. The along-slope piece matches the **rise**, the side opposite $\theta$.
> 2. $-254.8 \times \frac{12}{13} = -235.2$ N. The into-surface piece matches the **run**.
> 3. $98 = 26\,a_x$
> 4. $N - 235.2 = 0$, because the crate has no motion perpendicular to the surface.
> 5. $a_x \approx 3.77\ \text{m/s}^2$, $N = 235.2$ N, and $v^2 = 2a_x(13) = 98$, so $v \approx 9.90$ m/s.
>
> Mirroring the ramp changed which way "downhill" points on the page, but not the method. This ramp is gentler than the 3-4-5 ramp, so it gives a smaller acceleration and a surface push closer to the full weight.

---

### Boundary Conditions & Failure Modes

#### Wrong picture 1: "The normal force is $mg$"

Try it on the 3-4-5 ramp with $N = 98$ N. The perpendicular net force would be $98 - 78.4 = 19.6$ N **outward**. The crate would then accelerate off the ramp at $1.96\ \text{m/s}^2$, which does not happen.

The vertical wall exposes the same error: a surface that is not being pressed does not push with $mg$.

#### Wrong picture 2: "There is weight, and also a downhill force"

Drawing $mg$ **and** a separate 58.8 N downhill force counts that pull twice. The acceleration would come out as $11.76\ \text{m/s}^2$, so a crate on a ramp would beat a dropped stone.

Draw either $mg$ or its two pieces as the acting arrows. If you draw both, make the pieces dashed and leave the original out of your sum.

#### When $N = mg\cos\theta$ breaks

This result holds only if **no other force has a perpendicular part** and **the incline is not accelerating**.

**Another perpendicular force.** A hand pushes the 3-4-5 crate straight into the ramp with 30 N:

$$
N - 78.4 - 30 = 0 \;\Rightarrow\; N = 108.4\ \text{N}
$$

The along-slope equation is unchanged.

**Accelerating incline.** Put the ramp in a lift accelerating upward at $2\ \text{m/s}^2$. The part of that acceleration perpendicular to the surface is $2\cos\theta$:

$$
N - mg\cos\theta = m(2\cos\theta) \;\Rightarrow\; N = 10(9.8+2)(0.8) = 94.4\ \text{N}
$$

#### Other traps

| Situation | What to do |
| --- | --- |
| Angle is measured from the **vertical** | Redraw the triangle, because sine and cosine trade places relative to the angle given |
| Your solution gives $N < 0$ | The surface cannot pull, so contact has been lost and the contact assumption is false |
| Surface is rough | It can also push along itself, which is the subject of the next unit |
| Surface is curved | Its direction keeps changing, and $a_y = 0$ is generally false |

---

### Exit Check (Unassisted Problem & Transfer)

Work each one on paper before opening its key.

> [!question] 1. Unassisted problem  
> A 4.0 kg box is released from rest on a smooth $25^\circ$ ramp ($\sin 25^\circ = 0.423$, $\cos 25^\circ = 0.906$). Draw the diagram, then find $N$, the acceleration, and the time taken to slide 2.0 m. Check your two formulas at $0^\circ$ and $90^\circ$.

> [!check]- Answer & Why  
> The weight is $39.2$ N.
>
> - **Perpendicular:** $N = 39.2(0.906) \approx 35.5$ N, because $a_y = 0$.
> - **Along:** $39.2(0.423) = 4.0\,a_x$, so $a_x \approx 4.15\ \text{m/s}^2$.
> - **Time:** starting from rest, the area under the $v$–$t$ graph is $\Delta x = \tfrac12 a_x t^2$. So $t = \sqrt{2(2.0)/4.15} \approx 0.98$ s.
> - **Limits:** at $0^\circ$, $a_x = 0$ and $N = mg$. At $90^\circ$, $a_x = g$ and $N = 0$.

> [!question] 2. Transfer: going uphill  
> A puck is flicked **up** a smooth $30^\circ$ ramp at 4.9 m/s. Give the size and direction of its acceleration (a) while rising, (b) at the highest point, and (c) while returning. How far up the surface does it travel?

> [!check]- Answer & Why  
> It is $g\sin 30^\circ = 4.9\ \text{m/s}^2$ **down the slope** in all three cases. After the flick ends, the hand no longer touches the puck, so no "force of the flick" travels with it. The forces are still only weight and normal force.
>
> At the top the velocity is zero for an instant, but it is still changing, so the acceleration is not zero.
>
> With $+x$ down the slope, $v_0 = -4.9$ m/s and $v = 0$ at the top. From $v^2 = v_0^2 + 2a\Delta x$: $0 = 24.01 + 9.8\,\Delta x$, so $\Delta x = -2.45$ m. The puck travels **2.45 m up the slope**.

> [!question] 3. Transfer: a new force direction  
> A hand holds the 10 kg crate **at rest** on the smooth 3-4-5 ramp (high end on the left) by pushing **horizontally** to the left, into the ramp. Find the push $F$ and the normal force $N$. Explain why $N$ compares with $mg$ the way it does.

> [!check]- Answer & Why  
> Split $F$ along the same tilted axes. The angle between a horizontal arrow and the slope line is $\theta$, so:
>
> - $F\cos\theta = 0.8F$ points **up** the slope.
> - $F\sin\theta = 0.6F$ points **into** the surface.
>
> Both accelerations are zero:
>
> - $x$: $58.8 - 0.8F = 0$, so $F = 73.5$ N.
> - $y$: $N - 78.4 - 0.6(73.5) = 0$, so $N = 122.5$ N.
>
> Here $N$ is **larger** than $mg = 98$ N. The ramp must balance the perpendicular part of the weight and also the perpendicular part of the hand's push. Reusing $N = mg\cos\theta$ would miss 44.1 N.

---

### Retention Anchors

**Decision triggers**

- Object stays on a flat, tilted surface → put one axis along the surface and one perpendicular to it.
- Any force off those axes → draw its triangle and split it.
- Another force, or an accelerating ramp → solve for $N$ again from the perpendicular equation.

**Invariants**

- Changing axes changes the component numbers, never the force.
- The two weight pieces satisfy $(mg\sin\theta)^2 + (mg\cos\theta)^2 = (mg)^2$.
- For $\theta$ measured from the horizontal, the along-slope piece vanishes on flat ground and the into-surface piece vanishes on a vertical wall.
- $a = g\sin\theta$ applies to a smooth, non-accelerating incline with no extra force along the slope.

**Error traps**

- Writing $N = mg$ on a slope.
- Adding a "downhill force" on top of the weight.
- Memorising which piece gets sine without drawing the triangle.
- Thinking an object sliding uphill has an uphill force because it moves uphill.
