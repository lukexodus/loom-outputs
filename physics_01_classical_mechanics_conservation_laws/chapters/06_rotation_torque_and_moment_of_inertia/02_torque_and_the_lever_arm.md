## Torque and the Lever Arm

### Advance Organizer

**Where this fits.** Earlier in this chapter you learned to *describe* spinning: angle in radians, angular velocity $\omega$, angular acceleration $\alpha$, and the rim relations $v = r\omega$ and $a_t = r\alpha$. Those describe what a spin looks like. They do not say what makes a spin start, speed up or reverse.

**The problem this unit solves.** A force arrow has a size and a direction, but it does not say *where* it acts. Yet the same 50 N pull on a wrench behaves very differently at the tip, near the bolt, or along the handle. We need one signed number for "how strongly does this force try to turn things about a chosen point?" That number is **torque**.

**Three terms, defined before use:**

- **Axis**: the fixed point (in our flat x–y pictures, a line sticking out of the page through that point) that the object turns about. A bolt, a hinge and a wheel's centre are axes.
- **Line of action**: the infinitely long straight line that runs along a force arrow, extended forwards and backwards through the point where the force is applied.
- **Rigid**: an object that does not bend, so pushing at one point moves the whole object as one piece.

**One-sentence refreshers of what you need:**

- *Triangles (ch00.it05):* in a right triangle, $\sin\theta$ = opposite ÷ hypotenuse, and the shortest distance from a point to a line is the perpendicular one.
- *Vectors (ch00.it06):* an arrow splits into an x-part and a y-part, and the parts have signs.
- *Free-body diagrams (ch02.it04):* each force is drawn as an arrow starting at the place where it acts.

**Conventions for this unit.** All positions and forces lie in the x–y plane, and the axis is perpendicular to that plane. **Counterclockwise (CCW) is positive**, the same direction in which angles are measured when you use sine and cosine. When no axis is named, it is the origin.

```mermaid
flowchart LR
  A["Chosen axis O"] --> R["Position vector r: arrow from O to the point where the force acts"]
  B["Force vector F"] --> L["Line of action: infinite line along F through that point"]
  A --> D["Lever arm d: shortest distance from O to the line of action"]
  L --> D
  R --> P["Part of F perpendicular to r"]
  B --> P
  D --> T["Torque tau = F times d, sign by rotation sense"]
  P --> T2["Torque tau = r times F-perpendicular, same sign rule"]
  R --> X["Torque tau = r_x F_y minus r_y F_x"]
  B --> X
  T <-->|"always the same number"| X
  T2 <-->|"always the same number"| X
```

### Entry Prediction

> [!question] Entry Prediction  
> A wrench is 0.30 m long, with the bolt at one end (the axis). You apply the same 50 N force at the other end, three different ways:
>
> **A.** perpendicular to the handle (a sideways pull),  
> **B.** at 30° away from the handle's own direction (mostly along it, slightly sideways),  
> **C.** straight along the handle, directly away from the bolt.
>
> Commit before reading on: rank A, B, C from "turns the bolt hardest" to "least". Then say what would happen in case C if you pulled with 500 N instead.

> [!check]- Answer & Why  
> Ranking: **A > B > C**. A is hardest because the whole pull is sideways, which is the only kind that tries to swing the handle's tip around the bolt. B has only part of its pull sideways (half of it, because $\sin 30° = 0.5$). C is zero. A pull straight along the handle can only drag the tip directly away from the bolt, and a rigid wrench cannot swing that way. In C, 500 N gives *still zero*: its line of action runs straight through the bolt, so no amount of force makes it turn. This foreshadows the key idea: **direction and location matter, not just size.**

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a door)

Push a door at its handle, 0.8 m from the hinge, with a modest 20 N perpendicular to the door. It swings easily. Now push at a spot 0.05 m from the hinge with the *same* 20 N. It barely responds. You need around 16 times the force there to match the effect.

Two more experiences:

- Push at the handle but aim your push *along the door's face*, toward the hinge. The door does nothing, however hard you shove.
- Push perpendicular at the handle in the opposite direction, and the door swings the opposite way.

So three things control the turning effect: **how far** from the axis you push, **how sideways** your push is, and **which way** it turns. The next stage encodes all three in one picture.

#### Stage 2: Representational (the angled wrench pull)

Set the bolt at the origin O and lay the wrench along $+x$, so the handle tip is at $\vec r = (0.30,\,0)$ m. Pull with 50 N at 30° above the handle direction.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 330" role="img" aria-label="Angled wrench pull showing position vector r, force F, line of action, and the perpendicular lever arm d" style="max-width:480px;width:100%;height:auto">  
<title>(svg_diagram) Lever arm of a 30-degree wrench pull: d is the perpendicular distance from the axis O to the line of action of F</title>  
<line x1="60" y1="180" x2="260" y2="180" stroke="currentColor" stroke-width="8" stroke-linecap="round" opacity="0.35" />  
<circle cx="60" cy="180" r="7" fill="currentColor" />  
<text x="38" y="168" font-size="14" fill="currentColor">O (axis)</text>  
<line x1="60" y1="198" x2="260" y2="198" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<text x="130" y="216" font-size="14" fill="currentColor">r = 0.30 m</text>  
<line x1="110" y1="266.6" x2="400" y2="99.2" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
<text x="300" y="250" font-size="13" fill="currentColor">line of action of F</text>  
<line x1="260" y1="180" x2="364" y2="120" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="340" y="108" font-size="14" fill="currentColor">F = 50 N</text>  
<path d="M300,180 A40,40 0 0 0 294.6,160" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="304" y="176" font-size="13" fill="currentColor">30°</text>  
<line x1="60" y1="180" x2="110" y2="266.6" stroke="currentColor" stroke-width="2.5" />  
<path d="M104,256.2 L114.4,250.2 L120.4,260.6" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="14" y="236" font-size="14" fill="currentColor">d = 0.15 m</text>  
<text x="14" y="254" font-size="12" fill="currentColor">(d = r sin 30°)</text>  
</svg>

Read the picture in three steps:

1. Extend the force arrow into its dashed line of action.
2. Drop the shortest segment from O to that line. It meets the line at a right angle, and its length is the **lever arm** $d$.
3. The triangle O–P–foot has hypotenuse $r = 0.30$ m and angle 30° at P, so $d = r\sin 30° = 0.15$ m.

#### Stage 3: Abstract (the invariant rule)

**Torque** about O is the force's size times its lever arm, with a sign for the turning sense:

$$
|\tau| = F\,d \qquad\text{where}\qquad d = r\sin\theta,
$$

with $\theta$ the angle between $\vec r$ and $\vec F$. In components, with $\vec r = (r_x, r_y)$ and $\vec F = (F_x, F_y)$:

$$
\tau = r_x F_y - r_y F_x
$$

The unit is the **newton-metre (N·m)**, which is force × distance. **Sign rule:** $\tau>0$ if the force tends to turn things counterclockwise about the axis, and $\tau<0$ if clockwise.

### Worked Example 1: One torque, three routes

*Setup:* $\vec r = (0.30,\,0)$ m, and $\vec F = (50\cos30°,\; 50\sin30°) = (43.30,\; 25.0)$ N.

**Route 1: Lever arm.**

- *Step:* find $d$ from the geometry. *Why:* torque depends only on the line of action, and $d$ is the distance from O to that line. $d = 0.30\sin30° = 0.15$ m.
- *Step:* multiply. $|\tau| = 50 \times 0.15 = 7.5$ N·m.

**Route 2: Perpendicular component.**

- *Step:* split $\vec F$ into a part along $\vec r$ and a part perpendicular to it. *Why:* only the perpendicular part can swing the tip around the bolt. $F_\perp = 50\sin30° = 25$ N, and the along-handle part, 43.3 N, contributes nothing.
- *Step:* $|\tau| = r\,F_\perp = 0.30 \times 25 = 7.5$ N·m.

**Route 3: Components.**

- *Step:* $\tau = r_xF_y - r_yF_x = (0.30)(25.0) - (0)(43.30) = 7.5$ N·m.

**Sign:** the pull points up from a handle lying to the right of the axis, so it tends to swing the tip CCW, and $\tau = +7.5$ N·m. This agrees with Route 3, whose output is already signed. In the first two routes you attach the sign by looking at the picture.

**Check:** all three routes give 7.5 N·m, which is half of the perpendicular-pull value (15 N·m) because $\sin30° = 0.5$. That is consistent with the entry prediction.

### Why the Components Formula Equals the Area of a Parallelogram

Place $\vec r$ and $\vec F$ tail-to-tail at the axis and complete the parallelogram. Its area is base × height. Take $\vec r$ as the base, so the base is $r$. The height is the part of $\vec F$ standing perpendicular to $\vec r$, which is $F\sin\theta$. So:

$$
\text{area} = r \cdot F\sin\theta = |\tau|
$$

The components formula $r_xF_y - r_yF_x$ is the determinant of the 2×2 table with rows $(r_x, r_y)$ and $(F_x, F_y)$. It gives this signed area: positive when turning from $\vec r$ toward $\vec F$ is counterclockwise, negative when clockwise.

**Numeric check.** Take $\vec r = (2, 1)$ m and $\vec F = (3, 4)$ N.

- Components: $\tau = (2)(4) - (1)(3) = 5$ N·m, positive, so CCW.
- Geometry: $|\vec r| = \sqrt5 = 2.236$ m, and $|\vec F| = 5$ N. The angle of $\vec r$ is $\tan^{-1}(1/2) = 26.57°$ and the angle of $\vec F$ is $\tan^{-1}(4/3) = 53.13°$, so $\theta = 26.57°$. Then $2.236 \times 5 \times \sin26.57° = 2.236 \times 5 \times 0.4472 = 5.00$. ✓

The determinant is an arithmetic shortcut to the same lever-arm number. It needs no angle and no picture, and it handles the sign automatically.

### Faded Examples

> [!question] Faded Example A (one step is yours)  
> *Top view of a door.* The hinge (axis) is at the origin, the closed door lies along $+x$, and you push at a point 0.9 m from the hinge with 30 N, aimed in the $-y$ direction (pressing the door shut).
>
> 1. Vectors: $\vec r = (0.9,\,0)$ m, $\vec F = (0,\,-30)$ N. *(given)*
> 2. Formula: $\tau = r_xF_y - r_yF_x$. *(given)*
> 3. **Your step:** compute $\tau$ with its sign, and say in words which way it turns the door.

> [!check]- Answer & Why  
> $\tau = (0.9)(-30) - (0)(0) = -27$ N·m. The negative sign means **clockwise**: the door tip at $+x$ is pushed toward $-y$, which swings it clockwise as seen from above. Cross-check by lever arm: the line of action is the vertical line $x = 0.9$, so $d = 0.9$ m and $|\tau| = 30 \times 0.9 = 27$. ✓ The sign comes from the direction of the push, not from the size of any number.

> [!question] Faded Example B (set up and finish it yourself)  
> The axis is at the origin. A force of 40 N pointing in the $+x$ direction acts at the point $\vec r = (0,\,0.25)$ m, straight above the axis.
>
> 1. Write $\vec F$ in components.
> 2. Compute $\tau$ (value and sign).
> 3. Find the lever arm $d$ by drawing the line of action. Check $|\tau| = Fd$.

> [!check]- Answer & Why  
> $\vec F = (40,\,0)$ N. $\tau = r_xF_y - r_yF_x = (0)(0) - (0.25)(40) = -10$ N·m, which is **clockwise**. The line of action is the horizontal line $y = 0.25$, whose distance from the origin is $d = 0.25$ m, so $|\tau| = 40 \times 0.25 = 10$ N·m. ✓ Sense check: pushing right on the *top* of a wheel turns it clockwise. Notice that $r_x = 0$ and $F_y = 0$, so only the second product survived. Here $r_y$ is the perpendicular distance from the axis to a horizontal force's line of action.

### First-Principles Mechanism & Misconceptions

#### Why only the perpendicular part of the force counts

The wrench is rigid, so its tip stays a fixed distance from O. The tip can only travel along a circle around O, and that path's direction at any instant is tangent to the circle, perpendicular to $\vec r$ (velocity is tangent to the path). Split the force into two parts:

- **Along $\vec r$:** this pushes the tip toward or away from O. A rigid object forbids that motion, so this part has no turning effect.
- **Perpendicular to $\vec r$:** this points along the path the tip *can* follow. It carries the turning effect.

The multiplication by $r$ reflects an experimental fact about levers: for the same sideways push, the turning effect grows in proportion to the distance from the axis. Doubling the distance doubles it, and this is the proportional scaling you already know. Torque is *defined* as the product that matches this behaviour. Later units show what it predicts.

#### Why only the line of action matters

Slide the point of application along the force's own line by a multiple $s$ of the force, so $\vec r' = \vec r + s\vec F$. Then:

$$
\tau' = (r_x + sF_x)F_y - (r_y + sF_y)F_x = r_xF_y - r_yF_x + s(F_xF_y - F_yF_x) = \tau
$$

The extra terms cancel exactly. *Check:* with $\vec r = (2,1)$, $\vec F = (3,4)$, $s=1$, we get $\vec r' = (5,5)$ and $\tau' = (5)(4)-(5)(3) = 5$ ✓. So the same pull applied anywhere along its line of action gives the same torque. That is why we draw lines of action.

#### Boundary conditions

- **A torque is meaningful only about a stated axis.** Change the axis and the same force gives a different torque (see the contrasting cases).
- This unit stays in 2D: forces and positions in one plane, axis perpendicular to it. That is why one signed number suffices.
- The "perpendicular part" argument assumed a rigid object held at the axis.

#### Misconception 1: "A bigger force always gives a bigger torque"

> [!question] Predict  
> You push on a door with 100 N applied exactly at the hinge edge, and then with only 20 N applied perpendicular at the handle, 0.8 m from the hinge. Which gives the larger torque about the hinge?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** The handle push wins. At the hinge, $\vec r = (0,0)$, so $\tau = r_xF_y - r_yF_x = 0$ no matter how large $\vec F$ is. The handle push gives $(0.8)(20) = 16$ N·m. The 100 N push has a lever arm of zero because its line of action passes through the axis.  
> **Repair.** Force size is only *one* of three ingredients: size, direction (how sideways it is), and distance (lever arm). A force that passes through the axis, such as the 500 N pull along the handle in the entry prediction, has zero torque about it.

#### Misconception 2: "Torque is work, because both are N·m"

> [!question] Predict  
> You pull perpendicular on a 0.30 m wrench with 50 N, but the bolt is rusted solid and does not move at all. What are the torque about the bolt and the work done by your force?

> [!check]- Answer & Why (Refute → Repair)  
> **Refute.** The torque is $0.30 \times 50 = 15$ N·m, but the work is **zero**, because the point where you pull has not displaced. Work needs a displacement and uses the part of the force **parallel to that displacement**. Torque needs no motion and uses the part of the force **perpendicular to $\vec r$**, which measures distance from an axis. Matching units are a necessary check, not proof of same identity. Newton-metres count as joules only for energy. We write torque as N·m and never as J.  
> **Repair.** Think of two different measurements of the same pair of vectors, as the table in the next section shows.

### Contrasting Cases

All torques are about the origin unless stated. Positive means CCW.

| # | Situation | $\vec r$ (m) | $\vec F$ (N) | Lever arm $d$ (m) | $\tau$ (N·m) | What it teaches |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Wrench, sideways pull | (0.30, 0) | (0, 50) | 0.30 | **+15** | Full force is perpendicular; maximum for these numbers |
| 2 | Wrench, 30° pull | (0.30, 0) | (43.3, 25.0) | 0.15 | **+7.5** | Same force and place, less sideways, less torque |
| 3 | Wrench, pull along handle | (0.30, 0) | (50, 0) | 0 | **0** | Line of action passes through the axis |
| 4 | 20 N at door handle | (0.8, 0) | (0, 20) | 0.8 | **+16** | Small force, large arm |
| 5 | 100 N at hinge | (0, 0) | (0, 100) | 0 | **0** | Large force, no arm |
| 6 | Sideways pull, reversed | (0.30, 0) | (0, −50) | 0.30 | **−15** | Opposite sense gives opposite sign |

**One force, three axes.** A fixed 10 N downward force $\vec F = (0,-10)$ acts at the point $(1, 0)$. The position vector is measured from the axis to the point, so it changes with the axis:

| Axis at | $\vec r$ = point − axis | $\tau = r_xF_y - r_yF_x$ |
| --- | --- | --- |
| (0, 0) | (1, 0) | $-10$ N·m |
| (1, 0) | (0, 0) | $0$ |
| (2, 0) | (−1, 0) | $+10$ N·m |

The force never changed, yet torque went negative, zero, then positive. This is why *every* torque statement must name its axis.

**Non-example.** Two different products of the same vectors:

| Product | Formula | Picks out | Value for $\vec r=(2,1)$, $\vec F=(3,4)$ |
| --- | --- | --- | --- |
| Dot (the work-style projection; ch04.it01) | $r_xF_x + r_yF_y$ | the *parallel* part of $\vec F$ | 10 |
| 2D cross (torque) | $r_xF_y - r_yF_x$ | the *perpendicular* part of $\vec F$ | 5 |

*Check:* $10^2 + 5^2 = 125 = |\vec r|^2|\vec F|^2 = 5 \times 25$ ✓. The two products share the same magnitudes ($rF$) and split it with cosine and sine. An along-the-handle pull has dot = $rF$ and cross = 0. A sideways pull has the reverse.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why a pull directed straight along a wrench handle (away from the bolt) produces zero torque, using the words *line of action* and *lever arm*. Then write the components formula for torque and state the sign rule.

> [!check]- Answer & Why  
> The line of action of that pull passes through the bolt (the axis), so the shortest distance from the axis to the line, the lever arm, is 0 and $\tau = Fd = 0$. Physically, the force can only drag the rigid tip toward or away from the axis, never around it. Formula: $\tau = r_xF_y - r_yF_x$, with $\vec r$ measured from the axis to where the force acts. Positive is counterclockwise and negative is clockwise. Getting the signs correct is a matter of the order of the product: $r_xF_y$ first, $r_yF_x$ subtracted.

> [!question] 2. Discrimination  
> Which of these has the largest **magnitude** of torque about the axis? Compute each.  
> (a) 10 N perpendicular to $\vec r$, at $r = 2.0$ m.  
> (b) 40 N at $r = 1.0$ m, with 60° between $\vec r$ and $\vec F$.  
> (c) 100 N perpendicular to $\vec r$, at $r = 0.10$ m.  
> (d) 500 N directed along $\vec r$, at $r = 3.0$ m.

> [!check]- Answer & Why  
> (a) $10 \times 2.0 = 20$; (b) $40 \times 1.0 \times \sin60° = 34.6$; (c) $100 \times 0.10 = 10$; (d) $500 \times 3.0 \times \sin0° = 0$. **(b) is largest**, at 34.6 N·m. The trap is (d), which has by far the largest force but a line of action through the axis, so its torque is zero. Torque combines force, distance and angle, and no single one of them decides it.

> [!question] 3. Novel transfer  
> A crank has its axis at the origin. A force of $\vec F = (20,\,10)$ N acts at the point $\vec r = (-0.30,\,0.40)$ m.  
> (a) Find the torque (value and sense).  
> (b) Verify using $|\vec r|$, $|\vec F|$ and the angle between them.  
> (c) What is the torque of this same force about an axis located *at the point of application*?

> [!check]- Answer & Why  
> (a) $\tau = r_xF_y - r_yF_x = (-0.30)(10) - (0.40)(20) = -3 - 8 = -11$ N·m, so **11 N·m clockwise**. Sense check: the point is to the upper left, and pushing right on the upper side of an axis turns things clockwise.  
> (b) $|\vec r| = 0.5$ m and $|\vec F| = 22.36$ N. $\vec r$ points at $126.87°$ and $\vec F$ at $26.57°$, so $\vec F$ lies $100.3°$ clockwise from $\vec r$. Then $0.5 \times 22.36 \times \sin(-100.3°) = -11.0$ N·m ✓.  
> (c) With the axis at the point, $\vec r = (0,0)$, so $\tau = 0$. The torque depends on the axis chosen.

> [!question] 4. Spiral link (vectors and work)  
> A 50 N perpendicular pull acts at the tip of a 0.30 m wrench, so $\vec r = (0.30, 0)$ and $\vec F = (0, 50)$.  
> (a) Compute $\vec r\cdot\vec F = r_xF_x + r_yF_y$ and $\tau = r_xF_y - r_yF_x$.  
> (b) The wrench rotates the bolt, and the tip moves 0.01 m along the direction of the force. Using the work idea from ch04.it01, find the work done by the force over that displacement, and compare its unit with the torque's.

> [!check]- Answer & Why  
> (a) The dot product is $(0.30)(0) + (0)(50) = 0$, and the torque is $(0.30)(50) - (0)(0) = 15$ N·m. A perpendicular pull has no part along $\vec r$ (dot = 0) and all of its size perpendicular (cross at its maximum). The two products are complementary projections of $\vec F$ relative to $\vec r$.  
> (b) Work is the force's parallel part times displacement: $50 \times 0.01 = 0.5$ J. This is a different quantity from the 15 N·m torque. Torque exists even when the displacement is zero (the rusted bolt), and work does not. The work here uses the displacement of the point, parallel to the force, whereas the torque uses the distance from the axis, perpendicular to the force.

### Retention Anchors

**Lean primitives**

- *Axis*: the chosen point (axis perpendicular to the page) about which turning is measured.
- *Line of action*: the infinite line along a force through where it acts.
- *Lever arm $d$*: the shortest (perpendicular) distance from the axis to the line of action.
- *Torque*: $|\tau| = F\,d = r\,F_\perp = rF\sin\theta$, with units N·m.
- *Signed form*: $\tau = r_xF_y - r_yF_x$, which is the signed area of the parallelogram built from $\vec r$ and $\vec F$. CCW is positive, CW is negative.

**Causal edges**

- Only the part of $\vec F$ perpendicular to $\vec r$ can swing a rigid tip around the axis, so only that part counts.
- Torque depends on the line of action alone, so sliding the force along its line changes nothing.
- Changing the axis changes $\vec r$ and so changes $\tau$, even though the force is unchanged.
- Swapping the force's turning sense flips the sign.

**Refuted misconceptions**

- *"Bigger force always means bigger torque"*: a force through the axis has zero torque however large it is. Size, direction and distance all matter.
- *"Torque is work because both are N·m"*: torque needs no displacement and uses the part of $\vec F$ perpendicular to $\vec r$, while work needs displacement and uses the part parallel to it. Quote torque in N·m, never in J.

**Boundary:** a torque is meaningful only about a stated axis. In this unit all forces and positions lie in one plane and the axis is perpendicular to it. The next unit (ch06.it03) places several of these signed torques on one object.
