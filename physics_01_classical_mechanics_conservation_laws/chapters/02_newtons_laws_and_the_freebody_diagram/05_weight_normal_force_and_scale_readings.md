## Weight, Normal Force, and Scale Readings

### Advance Organizer

**Where this fits.** In the last unit (ch02.it04) you learned the drawing rule: pick one object, draw it as a dot, and add one arrow for every push or pull on it, each from a named agent. This unit turns two of those arrows into numbers.

**The problem it solves.** A bathroom scale seems to "measure your weight." Yet in an accelerating lift the same scale shows a different number, and you haven't changed. This unit explains why, and gives a method to predict the number.

**Three new ideas:**

1. **Weight** is Earth's pull on an object. Its size is $W = mg$, with $g \approx 9.8\ \text{m/s}^2$. (Some books define "weight" as the scale reading. Here the two are kept separate.)
2. **Normal force** $N$ is the push of a surface on an object. "Normal" means perpendicular to the surface, so for a floor it points straight up. It is *solved for* using $\Sigma F = ma$, never assumed.
3. **Scale reading** is the size of the push you exert on the scale. By the third law (ch02.it03) that equals $N$. A reading of $N = 0$ means the surfaces are not pressing on each other.

**Defaults used throughout.** Up is positive, air is ignored, the person is a point-particle who stays standing on the floor, and $g = 9.8\ \text{m/s}^2$.

> [!question] Entry Prediction  
> A 60 kg person stands on a bathroom scale in a lift at rest. The scale reads 588 N, which is $60 \times 9.8$. The lift now **speeds up upward** at $2.0\ \text{m/s}^2$. Commit to a prediction: does the reading go up, go down, or stay at 588 N? Roughly by how much?
>
> > [!check]- Answer & Why  
> > It rises to **708 N**. The person is accelerating upward, so the net force must point up: $\Sigma F_y = ma_y = 60 \times 2.0 = 120$ N. Earth still pulls down with 588 N. The scale must therefore push up with $588 + 120 = 708$ N. The scale reading follows from the motion, not only from the mass.

### Intuition to Formalism (Concreteness Fading)

**Concrete: standing still.** Take the 60 kg person on the scale as the system. Two named agents touch or pull on them:

- **Earth** pulls down: $W = mg = 60 \times 9.8 = 588$ N. This is a long-range force.
- **The scale** pushes up with the unknown force $N$. This is a contact force.

With up positive, the vertical equation is $\Sigma F_y = N - W = ma_y$. At rest $a_y = 0$, so $N = W = 588$ N. These two are equal here **because the acceleration is zero**, not because they are a third-law pair. They act on the *same* body, so they cannot be a pair.

**Representational: diagram and table.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 230" width="360" role="img" aria-label="(svg_diagram) Free-body diagram of a person on a scale">  
<title>(svg_diagram) Free-body diagram: person as a dot, N up from the scale, W down from Earth</title>  
<line x1="120" y1="104" x2="120" y2="35" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<line x1="120" y1="116" x2="120" y2="185" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<circle cx="120" cy="110" r="6" fill="currentColor" />  
<text x="136" y="60" fill="currentColor" font-size="14">N (scale pushes up)</text>  
<text x="136" y="170" fill="currentColor" font-size="14">W = mg (Earth pulls down)</text>  
<text x="10" y="215" fill="currentColor" font-size="12">Up is +. Arrows are equal only because a = 0.</text>  
</svg>

Now keep the same diagram but change the acceleration. Each row uses $m = 60$ kg and $W = 588$ N:

| Lift situation | $a_y$ (m/s²) | $N - 588 = 60\,a_y$ | $N$ |
| --- | --- | --- | --- |
| At rest, or steady speed | 0 | $N - 588 = 0$ | 588 N |
| Speeding up, upward | +2.0 | $N - 588 = 120$ | 708 N |
| Speeding up, downward | −2.0 | $N - 588 = -120$ | 468 N |
| Free fall | −9.8 | $N - 588 = -588$ | 0 N |

**Abstract: the rule.** Solving the vertical equation for $N$ gives

$$
N = m(g + a_y) \qquad (\text{up positive})
$$

Here $N$ is the *output* of the equation. Only $a_y$ and the other forces decide it. Velocity does not appear, so a lift moving up at steady speed gives the same $N$ as a lift at rest.

### Worked Example: Lift Speeding Up Downward

**Problem.** A 60 kg person stands on a scale in a lift that accelerates downward at $2.0\ \text{m/s}^2$. Find the scale reading in newtons.

1. **Choose the system.** Take the person as a dot. They stay on the floor, so their acceleration equals the lift's. *Why:* the equation $\Sigma F = ma$ needs the acceleration of the object we drew, and here that is known from the lift.
2. **Inventory the forces.**
   - Earth pulls down: $W = 60 \times 9.8 = 588$ N.
   - The scale pushes up with unknown $N$.
   - Nothing else touches the person. *Why:* every arrow needs a named agent, and air is ignored.
3. **Set the sign convention.** Up is positive, so $a_y = -2.0\ \text{m/s}^2$. *Why:* one convention for the whole problem prevents sign errors.
4. **Write the component equation.** $\Sigma F_y = N - 588 = 60 \times (-2.0) = -120$ N. *Why:* the net force must point down, since the acceleration points down.
5. **Solve.** $N = 588 - 120 = 468$ N.
6. **Check.** The units are newtons, as they should be. Also $N < W$, which matches a longer downward arrow in the diagram, so the net force is down. A display that shows kilograms divides by $g$ and would show about $468 / 9.8 \approx 47.8$ kg.
7. **Link to the third law.** The person pushes down on the scale with 468 N, equal to $N$ and opposite in direction. This pair acts on two *different* bodies (the scale and the person). The scale responds to the push on *itself*, so the reading is 468 N.

### Faded Example: Angled Push on a Box

**Problem.** A 10 kg box rests on a flat floor. A hand pushes it with 50 N, aimed $30^\circ$ **below** the horizontal, so it presses down and forward. The box stays on the floor. Find $N$. Only the vertical equation is needed, because components are handled one at a time (ch02.it04).

**Step 1 (given).** The system is the box. The forces are $W = 10 \times 9.8 = 98$ N down, the unknown $N$ up, and the hand's 50 N at $30^\circ$ below horizontal. The box stays on the floor, so $a_y = 0$.

> [!question] Step 2: Find the vertical component of the hand's push, with its sign (up positive).
>
> > [!check]- Answer & Why  
> > $P_y = -50 \sin 30^\circ = -25$ N. The push points partly downward. For a $30^\circ$ angle measured from the horizontal, the vertical side of the triangle uses sine. The minus sign records "downward" in our convention.

> [!question] Step 3: Write $\Sigma F_y$ with all three vertical terms and set it equal to $ma_y$.
>
> > [!check]- Answer & Why  
> > $N - 98 - 25 = 10 \times 0$. Each vertical force enters with its sign: $N$ is up (+), $W$ is down (−), and the push's vertical part is down (−). The sum is zero because the box does not accelerate vertically.

> [!question] Step 4: Solve for $N$ and say how it compares with $mg$.
>
> > [!check]- Answer & Why  
> > $N = 98 + 25 = 123$ N, which is more than $mg = 98$ N. The floor must support the box's weight *and* the downward part of the push. A scale under the box would read 123 N, even though the box's mass and Earth's pull are unchanged.

### First-Principles Mechanism & Misconceptions

**Why $N$ adjusts itself.** A surface is not perfectly rigid. When something presses on it, it squeezes by a tiny, invisible amount, and it pushes back harder the more it is squeezed. The squeeze grows until the push-back is exactly what the situation needs, and then it stops. That is why $N$ is *solved for*: the surface supplies whatever push the motion requires.

**Boundary condition: $N \ge 0$.** A surface can push but cannot pull, because there is no glue in this model. If your equation gives a negative $N$, the assumption "the object stays on the surface" has failed. Set $N = 0$ and solve the motion again.

**Misconception 1: "The normal force always equals $mg$."**

> [!question] Predict  
> Name a situation in which $N \ne mg$ for an object resting on a surface, and explain why the idea "$N$ is the reaction to weight" is wrong.
>
> > [!check]- Answer & Why (Refute)  
> > In the lift speeding up upward, $N = 708$ N while $mg = 588$ N. In the angled push, $N = 123$ N while $mg = 98$ N. As for "reaction to weight": $N$ and $W$ both act on the *same* body, so they cannot be a third-law pair. The partner of $W$ is the person's pull on *Earth*. The partner of $N$ is the person's push on the *scale*.

**Repair.** $N$ is not a copy of $mg$. It is whatever value makes $\Sigma F_y = ma_y$ true. It equals $mg$ only when nothing else acts vertically and $a_y = 0$.

**Misconception 2: "In free fall or orbit, gravity is turned off."**

> [!question] Predict  
> The scale in a freely falling lift reads 0 N. Is gravity switched off? Use $\Sigma F = ma$ to decide.
>
> > [!check]- Answer & Why (Refute)  
> > No. If gravity were off, the net force would be zero, so $a = 0$. The lift and person would drift at constant velocity instead of speeding up. In ch01.it04 free fall has $a = 9.8\ \text{m/s}^2$ downward, so the net force is $mg$ downward. That is Earth's pull *alone*. The person and the scale fall together at the same rate, so they do not squeeze each other, and $N = 0$.

**Repair.** In free fall gravity is the *only* force. What disappears is the contact force $N$. Orbiting astronauts float for the same reason: gravity still pulls on them, and they and their station are falling together. Why they curve around Earth instead of dropping straight down is a later topic.

### Contrasting Cases

In every case the method is identical: draw all forces, choose up as positive, write $\Sigma F_y = ma_y$, and solve for $N$.

| Case | Setup | $a_y$ | $N$ | Compared with $W$ | What it teaches |
| --- | --- | --- | --- | --- | --- |
| A | 60 kg in a lift at steady speed | 0 | 588 N | equal | Velocity is irrelevant, so only acceleration matters |
| B | 60 kg in a lift speeding up upward at 2.0 m/s² | +2.0 | 708 N | larger | A net upward force needs a surface push that beats $W$ |
| C | 10 kg box, 50 N push $30^\circ$ below horizontal | 0 | 123 N | larger | An extra downward force can raise $N$ with *no* acceleration |
| D | 10 kg box, hand pulls it up with 50 N at $30^\circ$ above horizontal | 0 | 73 N | smaller | An upward part of the pull *lowers* $N$: $N = 98 - 25$ |
| **Non-example** | Same box, hand pulls with 200 N at $30^\circ$ above horizontal, assuming it stays on the floor | 0 (assumed) | $98 - 100 = -2$ N | impossible | $N < 0$ is forbidden, so the assumption is false |

**Resolving the non-example.** The upward part of the pull is $200 \sin 30^\circ = 100$ N, which is more than the 98 N weight. The floor cannot pull, so $N = 0$ and the box leaves the floor. Re-solving with $N = 0$ gives $a_y = (100 - 98)/10 = 0.2\ \text{m/s}^2$ upward.

**What stays the same:** the equation. **What changes:** which forces appear and what $a_y$ is. Only the non-example breaks the "stays in contact" assumption.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> For a person on a scale in a lift, write the vertical equation (up positive), solve it for $N$, and say which quantity is the unknown and which agents supply the forces.
>
> > [!check]- Answer & Why  
> > $N - mg = ma_y$, so $N = m(g + a_y)$. $N$ is the unknown. Earth supplies $mg$ downward and the scale supplies $N$ upward. $N$ is solved from the motion, not assumed to equal $mg$.

> [!question] 2. Discrimination  
> For a person standing on a scale, is the reading greater than, equal to, or less than $W$ in each case?  
> (a) The lift moves up at a steady 3 m/s.  
> (b) The lift moves up but is slowing down at $1.5\ \text{m/s}^2$.  
> (c) The lift moves down but is slowing down at $1.5\ \text{m/s}^2$.
>
> > [!check]- Answer & Why  
> > Decide the sign of $a_y$, not the direction of motion.  
> > (a) $a_y = 0$, so the reading equals $W$.  
> > (b) Moving up (+) while slowing means the acceleration points down: $a_y = -1.5$. Then $N = m(g - 1.5) < W$, so the reading is less than $W$.  
> > (c) Moving down while slowing means the acceleration points up: $a_y = +1.5$. Then $N = m(g + 1.5) > W$, so the reading is greater than $W$.

> [!question] 3. Novel transfer: run it backward  
> A 50 kg person's scale reads 400 N in a lift. Find $a_y$, and describe two possible motions of the lift.
>
> > [!check]- Answer & Why  
> > $W = 50 \times 9.8 = 490$ N. $400 - 490 = 50\,a_y$ gives $a_y = -1.8\ \text{m/s}^2$ (downward). The lift is either moving down and speeding up, or moving up and slowing down. Both have the same downward acceleration. The reading alone cannot tell you which one is happening.

> [!question] 4. Novel transfer: angled push  
> A 5.0 kg box sits on a flat floor. A hand pushes it with 30 N aimed $40^\circ$ below the horizontal, and the box stays on the floor. Find $N$.
>
> > [!check]- Answer & Why  
> > $W = 5.0 \times 9.8 = 49$ N. The push's downward part is $30 \sin 40^\circ \approx 19.3$ N. With $a_y = 0$: $N - 49 - 19.3 = 0$, so $N \approx 68.3$ N. The floor supports the weight plus the pressing part of the push.

> [!question] 5. Spiral link: free fall (ch01.it04)  
> A ball falls and air can be ignored. Use $\Sigma F = ma$ with only its weight to find $a_y$. Why does the result not depend on the ball's mass?
>
> > [!check]- Answer & Why  
> > $-mg = ma_y$, so $a_y = -g = -9.8\ \text{m/s}^2$. The mass cancels. A heavier ball feels a larger pull but also resists velocity change more, and the two effects match exactly. This is the ch01.it04 result, now derived from forces.

> [!question] 6. Spiral link: third-law pairs (ch02.it03)  
> For the 60 kg person standing on a scale in a lift at rest, name the third-law partner of the scale's push on the person. State the body it acts on and why the pair is *not* the same as "$N$ and $W$ balance."
>
> > [!check]- Answer & Why  
> > The partner is the person's push *down on the scale*, equal in size (588 N) and opposite in direction. It acts on the scale. A third-law pair always acts on two different bodies. $N$ and $W$ both act on the person and merely happen to balance because $a_y = 0$. In the accelerating lift they do not balance, yet each third-law pair is still equal and opposite.

### Retention Anchors

**Lean primitives**

- $W = mg$: Earth's pull, always down.
- $N$: a surface's push, perpendicular to the surface, solved from $\Sigma F = ma$.
- Scale reading = size of your push on the scale = $N$ (third law).
- For a person on a scale in a lift: $N = m(g + a_y)$, with up positive.

**Causal edges**

- Acceleration is set by net force, so $N$ is set by whatever acceleration and extra forces are present.
- A downward extra force raises $N$. An upward extra force lowers $N$.
- Only the sign of $a_y$ matters, not the direction of motion.

**Boundary**

- A surface can only push, so $N \ge 0$. A negative result means contact is lost and the problem must be re-solved with $N = 0$.

**Refuted misconceptions**

- "$N = mg$ always." It is false: $N$ is solved, and $N$ and $W$ are not a third-law pair.
- "Free fall means no gravity." It is false: gravity is the *only* force, and only $N$ vanishes.

**Next Steps**

- Next is ch03.it01 (Inclines and Tilted Axes in Force Models), which asks what changes when the surface is no longer flat.
