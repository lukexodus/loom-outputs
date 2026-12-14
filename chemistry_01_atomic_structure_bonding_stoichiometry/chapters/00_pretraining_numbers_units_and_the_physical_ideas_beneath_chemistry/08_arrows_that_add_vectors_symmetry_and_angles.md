## Arrows That Add: Vectors, Symmetry, and Angles

### Advance Organizer

**Where you are:** This is the last tool in the pre-training chapter, before we move to waves and light. Chemistry will later ask questions like "do these pushes and pulls on a molecule cancel, or is there a leftover?" You cannot answer that with plain arithmetic alone, because a push has a *direction* as well as a size.

**What you already have (quick refreshers):**

- *Basic arithmetic with a calculator:* you can add, subtract, multiply, and divide whole numbers, fractions, and decimals.
- *Reading x-y graphs:* you can find a point from its horizontal (x) and vertical (y) values.
- *Signed addition:* you have already added positive and negative charges, where $+3$ and $-3$ cancel to $0$.

**The problem this unit solves:** Two ropes pull on a ring. Does the ring move? The answer depends on both *how hard* and *which way* each rope pulls. By the end of this unit you will add arrows, predict cancellation by symmetry, and know exactly when cancellation fails.

**New terms (each defined when it first appears):** *vector*, *head-to-tail addition*, *symmetric cancellation*.

---

> [!question] Entry Prediction  
> Three friends pull on one ring with ropes lying flat on a table. Each pulls with exactly **10 newtons** (N, a unit of force). Friend A pulls to the right. Friend B pulls to the left.
>
> **(a)** What is the net pull on the ring from A and B together?  
> **(b)** A third friend C joins and pulls to the right with 10 N. What is the net pull now, and in which direction?
>
> Commit to numbers and directions before opening the answer.
>
> > [!check]- Answer & Why  
> > **(a)** The net pull is **0 N**. The two pulls have equal size and opposite directions, so each undoes the other, just like $+10$ and $-10$.
> >
> > **(b)** The net pull is **10 N to the right**. A and B still cancel, and C is left over. If you answered "30 N" you added lengths and ignored direction. This unit is about why that is wrong.

---

### Concrete-to-Abstract Model

#### Step 1: A grounded case, a walk

You walk **3 m east**, then **4 m north**. How far are you from where you started?

If you only add the distances, you get $3 + 4 = 7$ m. But that is the length of the path you walked, not your distance from the start. Picture it on graph paper: you end up at the point $(3, 4)$. The straight line from the start to that point is the hypotenuse of a right triangle with sides 3 and 4, so its length is $\sqrt{3^2 + 4^2} = \sqrt{25} = 5$ m.

So the "sum" of the two walks is **5 m in a northeast-ish direction**, not 7 m. Direction changed the answer.

#### Step 2: Name the idea

A **vector** is a quantity that has both a **magnitude** (how big, with units) and a **direction** (which way). We draw a vector as an **arrow**: the arrow's length shows the magnitude and the arrow's pointing shows the direction.

A plain number such as "10 N" has magnitude only. A vector says "10 N *at 0°*," where angles in degrees are measured counterclockwise from the positive x direction (the "3 o'clock" direction, to the right).

| Direction | Angle |
| --- | --- |
| right (east) | 0° |
| up (north) | 90° |
| left (west) | 180° |
| down (south) | 270° |

#### Step 3: Head-to-tail addition (the structural picture)

To add two vectors graphically:

1. Draw the first arrow.
2. Start the second arrow at the **head** (pointed end) of the first, which is why this is called **head-to-tail**.
3. The sum is the arrow from the **tail** of the first to the **head** of the last.

(svg_diagram) Head-to-tail addition of 3 m east and 4 m north:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" role="img" aria-label="(svg_diagram) Head-to-tail addition: a 3 east arrow, then a 4 north arrow, with a 5-long sum arrow from the start to the end">  
 <g stroke="currentColor" fill="none" stroke-width="2">  
 <line x1="40" y1="210" x2="190" y2="210" marker-end="url(#ah)" />  
 <line x1="190" y1="210" x2="190" y2="30" marker-end="url(#ah)" stroke-dasharray="0" />  
 <line x1="40" y1="210" x2="188" y2="34" stroke-dasharray="6 4" marker-end="url(#ah)" />  
 </g>  
 <g fill="currentColor" font-size="14" font-family="sans-serif">  
 <text x="95" y="232">A: 3 m at 0°</text>  
 <text x="198" y="125">B: 4 m at 90°</text>  
 <text x="52" y="110">Sum: 5 m</text>  
 <text x="20" y="214">start</text>  
 </g>  
</svg>

*Reading the diagram:* the solid arrows are the two walks placed head-to-tail. The dashed arrow is their sum, drawn from the very start to the very end.

#### Step 4: The same thing by numbers (x-y components)

Drawing is slow. A faster method splits every arrow into an **x part** (how far right or left) and a **y part** (how far up or down). These parts are called **components**. Then you add all the x parts together and all the y parts together, which is ordinary signed arithmetic.

For an arrow of magnitude $M$ at angle $\theta$:

$$
x = M\cos\theta \qquad y = M\sin\theta
$$

(Press the `cos` and `sin` keys on your calculator, set to **degrees**.)

For a few angles you can skip the calculator:

| Angle $\theta$ | $\cos\theta$ | $\sin\theta$ |
| --- | --- | --- |
| 0° | 1 | 0 |
| 90° | 0 | 1 |
| 180° | −1 | 0 |
| 270° | 0 | −1 |
| 120° | −0.5 | 0.866 |
| 240° | −0.5 | −0.866 |

Then the sum's magnitude comes from the right-triangle rule:

$$
|\text{sum}| = \sqrt{(\text{total } x)^2 + (\text{total } y)^2}
$$

#### Step 5: Symmetry as a shortcut

Now the key idea for chemistry. Suppose **equal** arrows (same magnitude) are spread around a point at equal angle gaps:

- **Two arrows, 180° apart:** $x$ parts are $+M$ and $-M$, $y$ parts are $0$. The sum is $0$.
- **Three arrows, 120° apart:** this is the idea we check below. The sum is $0$.
- **Four arrows, 90° apart:** opposite pairs cancel, so the sum is $0$.

**Invariant:** *Equal arrows in a perfectly symmetric arrangement sum to zero.*

**Boundary condition:** this needs **both** conditions at once. The magnitudes must be equal **and** the spacing must be exactly symmetric. Remove one arrow, shorten one arrow, or nudge one angle, and a net arrow remains.

(svg_diagram) Three equal arrows at 120° spacing:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 280" role="img" aria-label="(svg_diagram) Three equal arrows from one point at 0, 120 and 240 degrees; they sum to zero">  
 <g stroke="currentColor" fill="none" stroke-width="2.5">  
 <line x1="140" y1="140" x2="250" y2="140" marker-end="url(#ah2)" />  
 <line x1="140" y1="140" x2="85" y2="45" marker-end="url(#ah2)" />  
 <line x1="140" y1="140" x2="85" y2="235" marker-end="url(#ah2)" />  
 </g>  
 <g fill="currentColor" font-size="14" font-family="sans-serif">  
 <text x="255" y="145">1 at 0°</text>  
 <text x="40" y="38">2 at 120°</text>  
 <text x="40" y="255">3 at 240°</text>  
 </g>  
</svg>

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: Add 6 N at 0° and 8 N at 90°

**Step 1: Split each arrow into components.**

- Arrow 1 (6 N at 0°): $x = 6\cos 0° = 6(1) = 6$, $y = 6\sin 0° = 0$.
- Arrow 2 (8 N at 90°): $x = 8\cos 90° = 8(0) = 0$, $y = 8\sin 90° = 8(1) = 8$.

*Why:* breaking arrows into x and y parts turns a direction problem into two separate signed-number additions.

**Step 2: Add the x parts and the y parts separately.**

- Total $x = 6 + 0 = 6$ N
- Total $y = 0 + 8 = 8$ N

*Why:* x-direction pushes cannot cancel y-direction pushes, because they are at right angles. Each direction is its own bookkeeping column.

**Step 3: Find the sum's magnitude.**

$$
|\text{sum}| = \sqrt{6^2 + 8^2} = \sqrt{36 + 64} = \sqrt{100} = 10 \text{ N}
$$

*Why:* the total x and total y form the two sides of a right triangle, and the sum is its hypotenuse.

**Step 4: Find the direction.** The sum points up and to the right, which is the upper-right quarter of the graph. Its angle from the x axis is $\tan^{-1}(8/6) \approx 53°$.

**Result:** **10 N at about 53°.** Notice that the lengths added to $6 + 8 = 14$ but the true sum is only 10, so adding lengths overcounts whenever the arrows are not pointing the same way.

#### Faded Example: Add 5 N at 0° and 5 N at 180°, plus 5 N at 0°

Steps 1 and 2 are done for you. You finish Step 3.

**Step 1 (done):** Components: Arrow 1 is $(+5, 0)$. Arrow 2 is $(-5, 0)$. Arrow 3 is $(+5, 0)$.

**Step 2 (done):** Total $x = 5 - 5 + 5 = 5$ and total $y = 0$.

> [!question] Faded Step  
> **Step 3:** What is the magnitude and direction of the sum? Then say which arrows cancelled and which did not.
>
> > [!check]- Answer & Why  
> > Magnitude $= \sqrt{5^2 + 0^2} = 5$ N, direction **0°** (to the right).
> >
> > Arrows 1 and 2 are equal and opposite, so they cancel as a pair. Arrow 3 has no partner, so it survives as the net arrow. This is the same logic as the three-friends prediction, now with components confirming it.

#### Misconception Repair

> [!question] Misconception 1: "Adding arrows means adding lengths."  
> A student says: "A 6 N pull and an 8 N pull on the same ring give 14 N." Under what condition is this true, and what is the answer when the pulls are at 90°?
>
> > [!check]- Answer & Why  
> > Lengths add only when the arrows point in the **same direction** (both at 0°, say). At 90° the answer is 10 N (worked example above). If the arrows point in **opposite** directions, the lengths *subtract*: 6 N right and 8 N left give 2 N left. Direction decides whether magnitudes add, partly cancel, or fully cancel.

> [!question] Misconception 2: "Any symmetric-looking arrangement cancels."  
> Three arrows are drawn 120° apart, but their magnitudes are 10 N, 10 N, and 5 N. Do they cancel? Use components, taking the 10 N arrows at 0° and 120° and the 5 N arrow at 240°.
>
> > [!check]- Answer & Why  
> > **No, they do not cancel.**
> >
> > - Arrow at 0°, 10 N: $(10, 0)$
> > - Arrow at 120°, 10 N: $(10 \times -0.5,\ 10 \times 0.866) = (-5,\ 8.66)$
> > - Arrow at 240°, 5 N: $(5 \times -0.5,\ 5 \times -0.866) = (-2.5,\ -4.33)$
> >
> > Total $x = 10 - 5 - 2.5 = 2.5$ and total $y = 0 + 8.66 - 4.33 = 4.33$.
> >
> > Magnitude $= \sqrt{2.5^2 + 4.33^2} = \sqrt{6.25 + 18.75} = \sqrt{25} = 5$ N.
> >
> > The angles were symmetric, but the magnitudes were not equal, so a 5 N net arrow remains. Symmetry of *angles alone* is not enough; both conditions must hold.

---

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation (unaided)  
> Explain in your own words, in two or three sentences, why three equal arrows at 120° spacing sum to zero but the same three arrows with one of them removed do not. Use the words *components* and *cancel*.
>
> > [!check]- Answer & Why  
> > With all three arrows at 0°, 120°, and 240° and equal magnitude $M$, the x components are $M$, $-0.5M$, and $-0.5M$, which total $0$. The y components are $0$, $+0.866M$, and $-0.866M$, which also total $0$. Both component columns cancel, so the sum is zero.
> >
> > If one arrow is removed, its partners are left without the arrows that balanced them. For example, removing the 240° arrow leaves x total $0.5M$ and y total $0.866M$, giving a net arrow of magnitude $M$. Cancellation needs the *complete* symmetric set.

> [!question] Exit Check 2: Novel application (unaided)  
> Four equal pulls of 12 N act on one ring at angles 0°, 90°, 180°, and 270°. Then the 270° pull is cut, leaving three pulls.  
> **(a)** What was the net pull before the cut?  
> **(b)** What is the net pull after the cut, and which direction does it point?
>
> > [!check]- Answer & Why  
> > **(a)** 0 N. The 0° and 180° pulls cancel, and the 90° and 270° pulls cancel.
> >
> > **(b)** After the cut, 0° and 180° still cancel, but the 90° pull (12 N up) has lost its partner. The net pull is **12 N at 90°**, pointing up, which is the direction *opposite* to the missing arrow. Removing one member of a cancelling set leaves an arrow equal and opposite to the removed one.

> [!question] Exit Check 3: Boundary case (unaided)  
> Two arrows are both 10 N, with one at 0° and the other at 90°. A student claims "they're equal, so they cancel." Find the sum and say what is wrong with the claim.
>
> > [!check]- Answer & Why  
> > Components: $(10, 0) + (0, 10) = (10, 10)$. Magnitude $= \sqrt{10^2 + 10^2} = \sqrt{200} \approx 14.1$ N at 45°.
> >
> > The claim fails because equal magnitude alone does not cause cancellation. Cancellation needs the arrows to be exactly **opposite** (180° apart for two arrows). At 90° they act in separate directions, and neither undoes the other.

---

### Retention Anchors

**Core primitives**

- A **vector** has magnitude *and* direction; draw it as an arrow.
- **Head-to-tail:** place the second arrow's tail at the first arrow's head; the sum runs from the first tail to the last head.
- **Components:** $x = M\cos\theta$, $y = M\sin\theta$; add x's with x's and y's with y's, then $|\text{sum}| = \sqrt{x_{\text{tot}}^2 + y_{\text{tot}}^2}$.

**Causal edges**

- Direction decides the sum: same direction adds lengths, opposite directions subtract, right angles combine by the right-triangle rule.
- Equal arrows at 180°, 120°, or 90° spacing cancel because every x column and every y column totals zero.
- Remove one arrow from a cancelling set and the leftover is equal and opposite to the removed arrow.

**Boundary conditions**

- Cancellation needs **equal magnitudes AND exact symmetry**. One unequal, missing, or misplaced arrow leaves a net arrow.
- Lengths add only when arrows point the same way.

**Forward link:** the next unit (ch00.it09) turns to waves and light. Later, when pushes and pulls on a molecule are drawn as arrows, the question "is there a net arrow?" will be answered with exactly the tools you just practised.
