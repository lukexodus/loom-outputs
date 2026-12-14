## Dot Product, Cross Product & Torque

### Advance Organizer

**Goal.** By the end of this unit you can (1) measure how much of one vector lies along another (the *dot product*), (2) build a new vector that points perpendicular to two others (the *cross product*), and (3) use the cross product to compute *torque*, the turning effect of a force.

**What you already have.**

- From ch00.it03: a vector is an arrow with a size and a direction, and it can be split into components along the axes.
- From ch00.it05: a force changes motion, and a push that is not aimed along the motion only partly "counts" toward it.

**When this procedure applies.** Use the dot product when the question is *"how much of this points along that?"* Use the cross product when the question is *"what does this turning or sideways effect look like?"* Later units reuse both: electric fields through surfaces, and magnetic forces on moving charges.

> [!question] Entry Prediction  
> (a) You push a heavy box across a floor. You push with 100 N, but your arm angles *straight down* into the floor, at exactly 90° to the direction the box could slide. How much of your 100 N pushes the box sideways along the floor?
>
> (b) A bolt is tightened with a wrench. You pull with the same 20 N each time. Which turns the bolt harder: pulling at the very end of the handle, or pulling halfway down the handle? And which is better, pulling at a right angle to the handle or pulling along the handle (toward or away from the bolt)?

> [!check]- Answer & Why  
> (a) **None.** A push at 90° to the motion has zero part along the motion; it only presses the box into the floor. The dot product will make this "aligned amount" precise, and it will be exactly zero at 90°.
>
> (b) Pulling at the **end** turns harder (a longer lever arm), and pulling **at a right angle** to the handle turns hardest. Pulling along the handle does nothing to turn it. The cross product will encode both facts at once: distance from the pivot and the sideways part of the force. Many people also guess that the turning "effect" must be a number only; the surprise is that it comes with a direction (the axis the bolt turns around).

### Conceptual Why + Worked Example, Part 1: The Dot Product

**Concrete first.** You push a box along the floor with 50 N, aimed 30° above the horizontal. Take the x-axis along the floor. Using sine and cosine as side ratios, the force splits into components:

$$
F_x = 50\cos 30^\circ \approx 43.3\ \text{N},\qquad F_y = 50\sin 30^\circ = 25\ \text{N}
$$

Only $F_x$ lies along the floor. That 43.3 N is the **aligned amount** of the force along the x-direction.

**Abstract it.** For any two vectors $\vec A$ and $\vec B$ with angle $\theta$ between them (placed tail to tail), the **dot product** is a single number:

$$
\vec A\cdot\vec B = |\vec A|\,|\vec B|\cos\theta
$$

Read it as: *(length of A) × (the part of B that lies along A).* The box example is this formula with $\vec B$ a unit vector (length 1) pointing along the floor: $\vec F\cdot\hat x = 50\cdot 1\cdot\cos 30^\circ = 43.3$.

**Component shortcut** (no angle needed). Multiply matching components and add:

$$
\vec A\cdot\vec B = A_xB_x + A_yB_y + A_zB_z
$$

Why this works: the box example gives $\vec F\cdot\hat x = F_x\cdot 1 + F_y\cdot 0 = F_x$. Multiplying by 1 keeps a component and multiplying by 0 discards it, so the sum keeps exactly the aligned pieces.

| Angle between vectors | $\cos\theta$ | Dot product |
| --- | --- | --- |
| 0° (same direction) | 1 | $+\,|A||B|$ (maximum) |
| 90° (perpendicular) | 0 | **0** |
| 180° (opposite) | −1 | $-\,|A||B|$ |

**Worked example.** Let $\vec A=(3,4)$ and $\vec B=(4,3)$. How aligned are they?

1. Multiply matching components: $3\cdot4=12$ and $4\cdot3=12$.
2. Add: $\vec A\cdot\vec B = 24$.
3. Find the lengths: $|\vec A|=\sqrt{9+16}=5$ and $|\vec B|=5$. *Rationale: the angle formula needs lengths.*
4. Solve for the angle's cosine by rearranging: $\cos\theta = 24/(5\cdot5)=0.96$. A calculator's inverse cosine gives $\theta\approx16.3^\circ$.
5. Sanity check: the arrows are nearly parallel, so a cosine near 1 is right.

### Conceptual Why + Worked Example, Part 2: Cross Product and Torque

**Concrete first.** A wrench is 0.25 m long, with the bolt at one end (the **pivot**, the point something turns around). Pull the far end with 20 N at a right angle to the handle. The bolt turns. Pull along the handle and nothing turns. Pull at 30° and it turns, but less.

**Abstract it.** Let $\vec r$ be the arrow from the pivot to where the force acts, and $\vec F$ the force. **Torque** is defined as

$$
\vec\tau = \vec r\times\vec F,\qquad |\vec\tau| = r\,F\sin\theta
$$

Here $\theta$ is the angle between $\vec r$ and $\vec F$. The factor $F\sin\theta$ is the sideways (perpendicular-to-handle) part of the force, so torque = *lever arm × sideways force*. Unit: newton-metre, $\text{N·m}$.

Compare the two products. The dot product used $\cos\theta$ and **vanishes at 90°**. The cross product uses $\sin\theta$ and **vanishes at 0° and 180°**, when the vectors are parallel or antiparallel.

(svg_diagram) Top view of a wrench: the lever arm $\vec r$, the force $\vec F$ at angle $\theta$, and its split into a useless along-handle part and a useful perpendicular part.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 230" role="img" aria-label="(svg_diagram) Wrench top view: r from pivot, F at angle theta, perpendicular component F sin theta">  
 <title>(svg_diagram) Wrench: r, F, and the perpendicular part F sin θ</title>  
 <circle cx="60" cy="170" r="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="38" y="200" font-size="13" fill="currentColor">pivot (bolt)</text>  
 <line x1="68" y1="170" x2="258" y2="170" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
 <text x="140" y="190" font-size="14" fill="currentColor">r (lever arm)</text>  
 <line x1="260" y1="170" x2="364" y2="110" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
 <text x="318" y="92" font-size="14" fill="currentColor">F</text>  
 <line x1="260" y1="170" x2="364" y2="170" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,4" />  
 <text x="300" y="188" font-size="12" fill="currentColor">F cos θ (no turning)</text>  
 <line x1="260" y1="170" x2="260" y2="110" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5,4" />  
 <text x="150" y="130" font-size="12" fill="currentColor">F sin θ (turns the bolt)</text>  
 <path d="M300,170 A40,40 0 0 0 295,150" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="304" y="158" font-size="13" fill="currentColor">θ</text>  
</svg>

**Direction: the right-hand rule.** Point the fingers of your right hand along the **first** vector ($\vec r$). Curl them toward the **second** ($\vec F$), the short way around. Your thumb points along $\vec r\times\vec F$. With $\hat x,\hat y,\hat z$ the unit vectors along the axes: $\hat x\times\hat y=\hat z$, $\hat y\times\hat z=\hat x$, $\hat z\times\hat x=\hat y$, and swapping any pair flips the sign, e.g. $\hat y\times\hat x=-\hat z$.

**Component formula:**

$$
\vec A\times\vec B=\big(A_yB_z-A_zB_y,\;\;A_zB_x-A_xB_z,\;\;A_xB_y-A_yB_x\big)
$$

**Worked example.** Wrench along $+x$: $\vec r=(0.25,0,0)$ m. Pull $\vec F=(0,20,0)$ N, straight along $+y$ (a right angle to the handle).

1. Magnitude from the angle rule: $\theta=90^\circ$, so $|\vec\tau|=0.25\cdot20\cdot\sin90^\circ=5$ N·m.
2. Direction by hand: fingers along $+x$, curl toward $+y$; thumb points $+z$ (out of the page toward you).
3. Check with components: $\tau_x=0\cdot0-0\cdot20=0$; $\tau_y=0\cdot0-0.25\cdot0=0$; $\tau_z=0.25\cdot20-0\cdot0=5$. So $\vec\tau=(0,0,5)$ N·m. ✓ Both methods agree.
4. Now tilt the pull to 30° from the handle: $\vec F=(20\cos30^\circ,\,20\sin30^\circ,\,0)=(17.3,\,10,\,0)$. Then $\tau_z = 0.25\cdot10-0\cdot17.3=2.5$. The angle rule gives $0.25\cdot20\cdot\sin30^\circ=2.5$ ✓. The along-handle 17.3 N contributed nothing.
5. Swap the order: $\vec F\times\vec r$ has $z$-component $0\cdot0-20\cdot0.25=-5$. **Same size, opposite direction.**

**Refuting two misconceptions.**

- *"$\vec A\times\vec B=\vec B\times\vec A$."* Step 5 shows the opposite: swapping the order flips the sign. The dot product is the symmetric one ($\vec A\cdot\vec B=\vec B\cdot\vec A$).
- *"The result lies in the same plane as the inputs."* Here $\vec r$ and $\vec F$ both lie flat in the x–y plane, yet $\vec\tau$ points along $z$, **perpendicular to both**. Physically, the torque's direction is the *axis* the bolt turns around, not a direction anything moves along.

**Check it by running it.**

```python
def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def cross(a, b):
    return (a[1]*b[2] - a[2]*b[1],
            a[2]*b[0] - a[0]*b[2],
            a[0]*b[1] - a[1]*b[0])

r = (0.25, 0, 0)
F = (0, 20, 0)
print(cross(r, F))   # z-component should be +5.0
print(cross(F, r))   # z-component should be -5.0
print(dot((3, 4), (4, 3)))  # should be 24
```

### Faded Example

Two partial solutions. Fill in the blanks before opening each key.

> [!question] Faded Part A: dot product  
> A cart can only roll along the direction $\hat d=(0.6,\,0.8)$ (a unit vector: check $0.36+0.64=1$). You push with $\vec F=(10,\,5)$ N.
>
> 1. Aligned amount $=\vec F\cdot\hat d = 10\cdot\_\_\_ + 5\cdot\_\_\_ = \_\_\_$ N.
> 2. If instead $\vec F=(8,\,-6)$ N, the aligned amount is $\_\_\_$, and the push is at $\_\_\_$° to the track.

> [!check]- Answer & Why
>
> 1. $10\cdot0.6+5\cdot0.8=6+4=\mathbf{10}$ N. Multiplying by the unit vector's components keeps exactly the part of $\vec F$ along $\hat d$.
> 2. $8\cdot0.6+(-6)\cdot0.8=4.8-4.8=\mathbf{0}$, so the push is at **90°** to the track. A zero dot product between nonzero vectors means perpendicular. The cart does not feel this push along its track at all.

> [!question] Faded Part B: torque  
> A 0.4 m wrench handle points along $+y$: $\vec r=(0,\,0.4,\,0)$ m. You push with $\vec F=(10,\,0,\,0)$ N along $+x$.
>
> 1. Magnitude: angle between $\vec r$ and $\vec F$ is $\_\_\_$°, so $|\vec\tau|=\_\_\_$ N·m.
> 2. Direction by hand: fingers along $+y$, curl toward $+x$. Thumb points $\_\_\_$.
> 3. Components: $\tau_z=r_xF_y-r_yF_x=\_\_\_$. So $\vec\tau=\_\_\_$.
> 4. Does the thumb direction match the sign in step 3?

> [!check]- Answer & Why
>
> 1. The angle is **90°**, so $|\vec\tau|=0.4\cdot10\cdot1=\mathbf{4}$ N·m.
> 2. Curling from $+y$ toward $+x$ is the reverse of the $\hat x\to\hat y$ curl, so the thumb points **$-z$** (into the page).
> 3. $\tau_z=0\cdot0-0.4\cdot10=-4$, and $\tau_x=\tau_y=0$, so $\vec\tau=\mathbf{(0,0,-4)}$ N·m.
> 4. Yes: negative $z$ is into the page. Matching magnitude and direction from two independent methods is the best error check you have.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Fix |
| --- | --- | --- |
| Treating the dot product as a vector | It is a single number (scalar); direction information is gone | Use it for "how much along," never for "which way" |
| Using $\cos\theta$ in a cross product (or $\sin\theta$ in a dot) | Gets the vanishing cases backwards | Dot vanishes at 90°; cross vanishes at 0° and 180° |
| Angle measured wrongly | $\theta$ must be between the vectors placed **tail to tail** | Slide one arrow so the tails meet before reading the angle |
| Swapping the order of a cross product | Sign flips silently | Write $\vec r\times\vec F$ with the position first, force second, and keep that order |
| Measuring $\vec r$ from the wrong point | Torque depends on which pivot you choose | $\vec r$ always starts **at the pivot** and ends where the force acts |
| Left hand instead of right | Direction reversed | Right hand only; this is a convention, and the component formula is the tiebreaker |
| Expecting a cross product in 2D | The result points out of the plane, so it needs a third axis | Treat 2D vectors as lying in the x–y plane; the answer is then only a $z$-component |

**Where the model stops applying.** The cross product (as used here) is a **3D** operation and the $\sin\theta$ rule only gives the *size*. Force and torque are two different things: a force can be nonzero while its torque about a chosen pivot is zero (push straight through the pivot), and the reverse is not possible for a single force at a nonzero $r$ unless $\vec F=0$.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A lever has its pivot at the origin. A force acts at $\vec r=(0.5,\,0,\,0)$ m with $\vec F=(0,\,0,\,-8)$ N.  
> (a) Find $\vec\tau=\vec r\times\vec F$ with the component formula.  
> (b) Find its direction with the right-hand rule and confirm it matches (a).  
> (c) What is $\vec F\times\vec r$?  
> (d) Are $\vec A=(2,3,1)$ and $\vec B=(4,-1,-5)$ perpendicular?

> [!check]- Answer & Why  
> (a) $\tau_x=r_yF_z-r_zF_y=0$; $\tau_y=r_zF_x-r_xF_z=0-0.5\cdot(-8)=+4$; $\tau_z=r_xF_y-r_yF_x=0$. So $\vec\tau=\mathbf{(0,\,4,\,0)}$ N·m, with size 4 N·m (matching $0.5\cdot8\cdot\sin90^\circ$).
>
> (b) Fingers along $+x$, curl toward $-z$. Since $\hat x\times\hat z=-\hat y$ and $\hat x\times(-\hat z)=+\hat y$, the thumb points $+y$ ✓.
>
> (c) $\vec F\times\vec r=\mathbf{(0,-4,0)}$ N·m. Swapping order flips the sign.
>
> (d) $\vec A\cdot\vec B=2\cdot4+3\cdot(-1)+1\cdot(-5)=8-3-5=0$. **Yes, perpendicular**: a zero dot product between nonzero vectors means $\cos\theta=0$.
>
> Note the output of (a) lies along $y$, perpendicular to both inputs (which lie along $x$ and $z$), again showing the cross product leaves the plane of its inputs.

> [!question] Novel transfer  
> A door is 0.8 m wide, hinged on one side. You push with 15 N on the handle at the far edge. Compare the torque about the hinge for: (i) pushing perpendicular to the door, (ii) pushing at 30° to the door's surface, (iii) pushing along the door's surface toward the hinge. Then: if you push at the same spot and angle (i) but from the *other face* of the door, what changes in $\vec\tau$?

> [!check]- Answer & Why  
> Treat the door's width as $\vec r$ (hinge to handle), so $r=0.8$ m and $|\vec\tau|=rF\sin\theta$ with $\theta$ the angle between $\vec r$ and $\vec F$.  
> (i) $\theta=90^\circ$: $|\vec\tau|=0.8\cdot15\cdot1=\mathbf{12}$ N·m, the maximum for this force.  
> (ii) $\theta=30^\circ$: $0.8\cdot15\cdot0.5=\mathbf{6}$ N·m.  
> (iii) $\theta=180^\circ$: $\sin180^\circ=0$, so **0**. The force aims straight at the hinge.  
> Pushing from the other face reverses $\vec F$, so $\vec\tau$ keeps its size (12 N·m) but **points the opposite way** along the hinge axis, which is the door swinging the other direction.

### Retention Anchors

**Decision triggers**

- "How much of this lies along that?" → **dot product**, $\;|A||B|\cos\theta=A_xB_x+A_yB_y+A_zB_z$; result is a number.
- "What turns, or what is perpendicular to both?" → **cross product**, $\;|A||B|\sin\theta$; result is a vector (torque: $\vec\tau=\vec r\times\vec F$).
- Need a direction → right-hand rule: fingers along the first vector, curl toward the second, thumb gives the result.

**Invariants**

- Dot product: zero at 90°, symmetric ($A\cdot B=B\cdot A$), and $\vec A\cdot\vec A=|\vec A|^2$.
- Cross product: zero at 0° and 180°, **anti-symmetric** ($A\times B=-B\times A$), always perpendicular to both inputs.
- Torque is *lever arm × sideways force*; only the sideways part of the force turns anything.

**Error traps**

- Swapping $\vec r$ and $\vec F$ (sign flips).
- Placing the cross-product result in the plane of its inputs (it is perpendicular to the plane).
- Using $\sin$ for the dot product or $\cos$ for the cross product.
- Forgetting that $\vec r$ is measured *from the pivot*.

**Spiral link.** This builds directly on ch00.it03: the components, magnitudes and unit vectors from adding arrows are exactly what you multiplied and combined here. Next, ch00.it07 returns to rates and adds the derivative rules the later circuit and wave units need.
