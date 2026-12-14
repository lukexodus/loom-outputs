## Momentum in Two Dimensions

### Advance Organizer

**Goal:** Solve a collision or break-up that happens on a flat surface, where objects can end up moving in *different directions* from where they started. You will find unknown final speeds and directions using only conservation of momentum, applied one axis at a time.

**Prerequisites, one line each:**

- **Triangles and trigonometry (ch00.it05):** In a right triangle, $a^2 + b^2 = c^2$, and an angle comes from the ratio of two sides via $\tan^{-1}$.
- **Vectors as arrows (ch00.it06):** An arrow can be split into an x-part and a y-part (its *components*), and arrows add by placing them tip to tail.
- **Collisions in one dimension (ch05.it03):** Momentum $p = mv$ is conserved in a collision because the two objects' pushes on each other are equal and opposite.

**Three new ideas:**

1. **Component-wise conservation:** Momentum is conserved separately along x and along y.
2. **Momentum arrow diagram:** A sketch of momentum arrows laid tip to tail, which shows whether your answer is believable.
3. **Speed and direction from components:** Turning final $(v_x, v_y)$ back into one speed and one angle.

**Where this applies:** A *glancing collision* is one where the objects meet off-centre, so they leave in directions different from how they arrived. This unit's procedure also covers cars meeting at an intersection and objects that burst apart. It works when the interaction is brief and nothing external pushes sideways during it.

```mermaid
flowchart TD
    A[Pick axes x and y, and a before/after snapshot] --> B[Write each object's momentum as x and y components]
    B --> C[Equation 1: total px before = total px after]
    B --> D[Equation 2: total py before = total py after]
    C --> E[Solve for at most TWO unknowns]
    D --> E
    E --> F[Speed = sqrt of vx squared plus vy squared; angle = inverse tan of vy over vx]
    F --> G[Check with the arrow diagram]
```

> [!question] Entry Prediction  
> Car A (1000 kg) drives east at 20 m/s. Car B (1500 kg) drives north at 10 m/s. They meet at an intersection and lock together. A student reasons: "Momentum of A is 20 000, momentum of B is 15 000, total is 35 000. The wreck has mass 2500 kg, so it moves at 35 000 ÷ 2500 = 14 m/s." Without calculating anything new, predict: is 14 m/s too big, too small, or right? And which way does the wreck slide?
>
> > [!check]- Answer & Why  
> > **Too big**, and the direction is **between east and north** (north-east). The student added two *magnitudes* as if both arrows pointed the same way. Momentum is a vector, so a car heading east and a car heading north contribute along different axes. Their sum is the diagonal of a right triangle, which is shorter than the two sides added. The correct speed is 10 m/s, found below.

### Conceptual Why + Worked Example

**Why each axis is conserved separately.** In 1D you saw that the two objects push on each other with equal and opposite forces, so their *impulses* (force × time) cancel and total momentum stays fixed. In 2D that push is an arrow, and an arrow that is equal and opposite to another cancels in *every* component. The x-parts cancel and the y-parts cancel. So if nothing outside pushes sideways during the collision:

$$
p_{x,\text{before}} = p_{x,\text{after}}, \qquad p_{y,\text{before}} = p_{y,\text{after}}
$$

This is the same idea as projectiles (ch01.it05). There, horizontal and vertical motion ran independently and time linked them. Here, x-momentum and y-momentum are bookkept independently, and the single event linking them is the collision.

**Refuting "magnitudes just add."** Take two identical 1000 kg cars meeting *head-on* at 20 m/s each. Choose east as $+x$:

$$
p_{\text{total}} = (+20\,000) + (-20\,000) = 0
$$

If magnitudes simply added you would get 40 000, yet we know the locked-together wreck stops dead. Direction is part of the quantity, so the signs carry it.

#### Worked Example: the intersection crash

**Step 1: Frame and snapshot.** East is $+x$, north is $+y$. "Before" is just before contact and "after" is just after the cars lock. The crash is brief, so friction from the road has no time to change momentum noticeably.

**Step 2: Components of each object.**

| Object | Mass | Velocity | $p_x = mv_x$ | $p_y = mv_y$ |
| --- | --- | --- | --- | --- |
| Car A | 1000 kg | $(+20, 0)$ m/s | $+20\,000$ | $0$ |
| Car B | 1500 kg | $(0, +10)$ m/s | $0$ | $+15\,000$ |
| **Total before** |  |  | **+20 000** | **+15 000** (kg·m/s) |

*Why a table:* it keeps the two axes from mixing and makes every sign visible.

**Step 3: One equation per axis.** After locking, the wreck has mass $2500$ kg and unknown velocity $(v_x, v_y)$.

$$
x:\; 2500\,v_x = 20\,000 \;\Rightarrow\; v_x = +8.0 \text{ m/s}
$$

$$
y:\; 2500\,v_y = 15\,000 \;\Rightarrow\; v_y = +6.0 \text{ m/s}
$$

*Why this works:* each equation holds one unknown, so there is nothing to eliminate.

**Step 4: Speed and direction from components.** The wreck's velocity is an arrow with an 8.0 east part and a 6.0 north part:

$$
v = \sqrt{8.0^2 + 6.0^2} = \sqrt{100} = 10 \text{ m/s}, \qquad \theta = \tan^{-1}\!\left(\frac{6.0}{8.0}\right) = 36.9^\circ \text{ north of east}
$$

**Step 5: Check with the arrow diagram.** Lay the momentum arrows tip to tail. The total must close the triangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 260" role="img" aria-labelledby="t1 d1" style="max-width:100%;height:auto">  
 <title id="t1">Momentum arrow diagram for the intersection crash (svg_diagram)</title>  
 <desc id="d1">Arrow p_A of 20000 points east. From its tip, arrow p_B of 15000 points north. The total arrow from the start to the tip of p_B has magnitude 25000 at 36.9 degrees above east.</desc>  
 <line x1="60" y1="200" x2="260" y2="200" stroke="`#2b6cb0`" stroke-width="3" marker-end="url(#aBlue)" />  
 <line x1="260" y1="200" x2="260" y2="50" stroke="`#c05621`" stroke-width="3" marker-end="url(#aOrange)" />  
 <line x1="60" y1="200" x2="260" y2="50" stroke="`#2f855a`" stroke-width="3" stroke-dasharray="6 4" marker-end="url(#aGreen)" />  
 <text x="130" y="225" fill="currentColor" font-size="13" font-family="sans-serif">p_A = 20 000 (east)</text>  
 <text x="272" y="130" fill="currentColor" font-size="13" font-family="sans-serif">p_B = 15 000</text>  
 <text x="272" y="146" fill="currentColor" font-size="13" font-family="sans-serif">(north)</text>  
 <text x="62" y="110" fill="currentColor" font-size="13" font-family="sans-serif">total = 25 000</text>  
 <text x="62" y="126" fill="currentColor" font-size="13" font-family="sans-serif">at 36.9°</text>  
 <text x="60" y="20" fill="currentColor" font-size="12" font-family="sans-serif">Scale: 10 px per 1000 kg·m/s</text>  
</svg>

The 3-4-5 shape gives $|p_{\text{total}}| = \sqrt{20\,000^2 + 15\,000^2} = 25\,000$ kg·m/s. Divide by $2500$ kg to get $10$ m/s, matching Step 4. The unit is also right: $\text{kg·m/s} \div \text{kg} = \text{m/s}$. Finally, the diagonal (25 000) is shorter than the 35 000 the student got by adding magnitudes.

*Energy sanity check:* kinetic energy before is $\tfrac12(1000)(20)^2 + \tfrac12(1500)(10)^2 = 275\,000$ J. After it is $\tfrac12(2500)(10)^2 = 125\,000$ J. Locking together loses energy, which is allowed. A result with *more* energy afterwards would signal an error.

### Faded Example

**Scenario:** Two identical pucks (2.0 kg each) sit on frictionless ice. Puck B is at rest. Puck A slides along $+x$ at 4.0 m/s and strikes B off-centre. Afterwards A moves with velocity $(+2.0, +1.5)$ m/s. Find B's velocity (speed and direction).

| Step | Work |
| --- | --- |
| 1. Frame | $+x$ along A's original path, $+y$ perpendicular on the ice. Snapshot: just before and just after contact. *(done)* |
| 2. Before | $p_x = 2.0(4.0) + 2.0(0) = 8.0$; $p_y = 0$ kg·m/s *(done)* |
| 3. x-equation | $8.0 = 2.0(2.0) + 2.0\,v_{Bx}$, so $v_{Bx} =$ **___** |
| 4. y-equation | $0 = 2.0(\_\_\_) + 2.0\,v_{By}$, so $v_{By} =$ **___** |
| 5. Speed and direction of B | **___** |
| 6. Check | Compare kinetic energy before and after. |

> [!question] Fill in Steps 3 to 6, then open the key.
>
> > [!check]- Answer & Why  
> > **Step 3:** $8.0 = 4.0 + 2.0\,v_{Bx}$, so $v_{Bx} = +2.0$ m/s.  
> > **Step 4:** A's y-velocity is $+1.5$, so $0 = 2.0(1.5) + 2.0\,v_{By}$, giving $v_{By} = -1.5$ m/s. The minus sign matters: the puck started with zero y-momentum, so if A leaves with upward (+y) momentum, B must carry away an equal *downward* amount.  
> > **Step 5:** $v_B = \sqrt{2.0^2 + 1.5^2} = 2.5$ m/s, at $\tan^{-1}(1.5/2.0) = 36.9^\circ$ **below** the +x axis. Here the signs of the components give the quadrant, so the angle must be stated relative to an axis.  
> > **Step 6:** Before, $K = \tfrac12(2.0)(4.0)^2 = 16$ J. After, $K = \tfrac12(2.0)(2.5)^2 \times 2 = 12.5$ J. Energy decreased, so the collision is possible and slightly inelastic. The pucks leave symmetrically about the original line, just as the sideways momenta cancel.

### Boundary Conditions & Failure Modes

**1. Two equations fix only two unknowns.** In the crash, "locking together" removed two unknowns because both cars shared one velocity. In a non-sticking glancing collision there are four unknowns ($v_{Ax}, v_{Ay}, v_{Bx}, v_{By}$) but still only two momentum equations. You need more information: *one* final angle or speed, or elasticity (kinetic energy conserved, which adds a third equation), plus one more fact. Without enough information the problem has many valid answers.

**2. An external push on one axis.** If a puck hits a smooth fixed wall, the wall pushes the puck *perpendicular* to itself. Momentum along the wall is still conserved, but momentum perpendicular to it is not, because the wall is an outside force on that axis. Conservation holds only for axes along which no outside impulse acts.

**3. A slow collision.** If friction or another outside force acts for a long time during the contact, the "brief collision" assumption fails and the before/after totals no longer match.

**4. Typical slips.**

| Slip | Symptom | Fix |
| --- | --- | --- |
| Adding magnitudes | Final speed larger than the arrow-diagram diagonal | Add components, not lengths |
| Dropped minus sign | B moves the wrong way | Write the sign next to every component in the table |
| Bare $\tan^{-1}$ | Angle in the wrong quadrant | State the angle relative to a named axis, using the signs |
| Using speed in $mv$ | Wrong $p_x$, $p_y$ | Use components $mv_x$, $mv_y$ |

> [!question] Quick Boundary Check  
> Two 1.0 kg pucks collide on ice and do *not* stick. You know both initial velocities and B's final speed only. Can momentum conservation alone give A's final velocity?
>
> > [!check]- Answer & Why  
> > **No.** You would have 3 unknowns left ($v_{Ax}, v_{Ay}$, and B's direction) but only 2 equations. A third relation, such as B's exit angle or elasticity, is required. Counting unknowns against equations before solving tells you if the problem is solvable.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A 0.20 kg puck slides east at 3.0 m/s. A 0.40 kg puck slides *south* at 2.0 m/s. They collide at a point and stick together. Using east as $+x$ and north as $+y$, find the speed and direction of the combined pucks. Draw the momentum arrow diagram and check it.
>
> > [!check]- Answer & Why  
> > **Before:** $p_x = 0.20(3.0) = +0.60$; $p_y = 0.40(-2.0) = -0.80$ kg·m/s.  
> > **After** (mass $0.60$ kg): $v_x = 0.60/0.60 = +1.0$ m/s; $v_y = -0.80/0.60 = -1.33$ m/s.  
> > **Speed:** $\sqrt{1.0^2 + 1.33^2} = 1.67$ m/s. **Direction:** $\tan^{-1}(1.33/1.0) = 53.1^\circ$ **south of east**. The minus sign on $p_y$ is what puts the result in the south-east quadrant.  
> > **Arrow check:** the legs 0.60 (east) and 0.80 (south) form a 3-4-5 triangle, so $|p| = 1.00$ kg·m/s, and $1.00/0.60 = 1.67$ m/s. This agrees with the component result.

> [!question] Transfer: A Break-up  
> A 4.0 kg object floats at rest in space and bursts into three pieces. A 1.0 kg piece flies off along $+x$ at 6.0 m/s. A 2.0 kg piece flies off along $+y$ at 3.0 m/s. Find the speed and direction of the remaining 1.0 kg piece.
>
> > [!check]- Answer & Why  
> > The object started at rest, so total momentum before is $(0, 0)$ and must stay $(0, 0)$ after, even though this is an explosion rather than a collision. The same axis-by-axis conservation applies.  
> > **x:** $0 = 1.0(6.0) + 2.0(0) + 1.0\,v_x$, so $v_x = -6.0$ m/s.  
> > **y:** $0 = 1.0(0) + 2.0(3.0) + 1.0\,v_y$, so $v_y = -6.0$ m/s.  
> > **Speed:** $\sqrt{6.0^2 + 6.0^2} = 8.5$ m/s, directed $45^\circ$ below the $-x$ axis (toward negative x and negative y), i.e. exactly opposite to the combined direction of the other two pieces' momenta. The 1.0 kg piece must carry away the momentum that balances the other two. Two unknowns, two equations: the procedure holds.

### Retention Anchors

**Decision triggers:**

- *Objects meet, lock, or burst apart on a flat surface, briefly, with no outside sideways push?* Use two conservation equations, one per axis.
- *Need a final speed or angle?* Get $(v_x, v_y)$ first, then $\sqrt{v_x^2 + v_y^2}$ and $\tan^{-1}(|v_y|/|v_x|)$, with the angle named relative to an axis.
- *More than two unknowns?* Stop and ask which extra fact you have (sticking, elasticity, an angle).

**Invariants:**

- For each axis with no outside impulse, total momentum before equals total momentum after.
- Components are signed; magnitudes alone never add.
- The total-momentum arrow closes the tip-to-tail triangle.

**Common error traps:**

- "Magnitudes just add" fails whenever directions differ, and head-on equal cars sum to zero.
- Two equations cannot pin down four unknowns.
- A wall or other outside force destroys conservation along its own axis.
