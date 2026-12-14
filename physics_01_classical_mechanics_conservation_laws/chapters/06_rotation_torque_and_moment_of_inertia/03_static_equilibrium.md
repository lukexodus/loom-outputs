## Static Equilibrium

### Advance Organizer

**Goal.** You will find the forces that hold a beam or ladder still, and find the moment it starts to tip or slip.

**Terms you need**

| Term | Plain meaning |
| --- | --- |
| **Static** | At rest, and staying at rest |
| **Rigid body** | An object whose bending or squashing is small enough to ignore |
| **Support force** | A force from whatever holds the object: floor, wall, hinge, cable |
| **Pivot** | The point you choose to measure torques about |
| **Line of action** | The straight line through a force arrow, extended both ways |
| **Uniform** beam | Mass spread evenly along its length |

**Refreshers**

- **Two linked equations:** solve one equation for an unknown, then substitute it into the other.
- **Centre of mass:** it is the mass-weighted average position, $x_{cm}=\sum m_i x_i / \sum m_i$.
- **Torque:** it is force × perpendicular lever arm, counterclockwise positive, or in components $\tau = xF_y - yF_x$ with $x, y$ measured from the pivot.

**When to use this procedure:** an object is at rest, forces act at *different places* on it, and you want an unknown force, position or limit.

> [!question] Entry Prediction  
> You hold a steering wheel at 9 o'clock and 3 o'clock. Your left hand pushes **up** with 10 N and your right hand pushes **down** with 10 N. The two pushes add to zero. Does the wheel stay still?

> [!check]- Answer & Why  
> **No. It turns clockwise.** Zero net force means the wheel's centre does not accelerate. It says nothing about turning. Each hand twists the wheel the same way, so the two torques add even though the two forces cancel.

---

### Conceptual Why + Worked Example

#### Why one condition is not enough

Put numbers on the steering wheel, with radius 0.18 m and the pivot at the centre.

| Hand | $x$ (m) | $F_y$ (N) | $\tau = xF_y$ (N·m) |
| --- | --- | --- | --- |
| Left | $-0.18$ | $+10$ | $-1.8$ |
| Right | $+0.18$ | $-10$ | $-1.8$ |
| **Total** |  | **0** | **$-3.6$** |

A flat rigid body can move in three ways: shift sideways, shift up or down, and turn. To stay still, it needs one condition for each:

$$
\sum F_x = 0 \qquad \sum F_y = 0 \qquad \sum \tau = 0
$$

This changes how you draw. A point-particle free-body diagram puts every force on one dot. An **extended free-body diagram** draws the object's shape and puts each arrow *where that force acts*, because location decides torque.

#### Where to draw the weight

Gravity pulls on every piece of an object. Take a very light rod with 1 kg at $x=0.5$ m and 3 kg at $x=1.5$ m, and measure torques about $x=0$.

- Piece by piece: $-(0.5)(9.8) - (1.5)(29.4) = -49$ N·m
- All 4 kg at the centre of mass, $x_{cm}=1.25$ m: $-(1.25)(39.2) = -49$ N·m

They match because $\sum m_i g x_i = g\sum m_i x_i = Mg\,x_{cm}$. So **draw the whole weight as one arrow at the centre of mass**. This holds when $g$ is the same across the object, which is true for everyday sizes.

#### Worked Example 1: a loaded beam

A uniform 20 kg beam, 4.0 m long, rests on supports A (left end) and B (right end). A 30 kg box sits 1.0 m from A. Find both support forces.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 245" width="520" role="img">  
<title>Extended free-body diagram of the loaded beam (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="245" fill="`#ffffff`" />  
<text x="260" y="24" text-anchor="middle" font-size="14" fill="`#111111`">Loaded beam: extended free-body diagram (svg_diagram)</text>  
<rect x="60" y="90" width="400" height="12" fill="`#dddddd`" stroke="`#111111`" />  
<circle cx="260" cy="96" r="4" fill="`#111111`" />  
<line x1="60" y1="165" x2="60" y2="114" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="60,102 54,115 66,115" fill="`#1d4ed8`" />  
<line x1="460" y1="165" x2="460" y2="114" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="460,102 454,115 466,115" fill="`#1d4ed8`" />  
<line x1="160" y1="102" x2="160" y2="150" stroke="`#b91c1c`" stroke-width="3" />  
<polygon points="160,162 154,149 166,149" fill="`#b91c1c`" />  
<line x1="260" y1="102" x2="260" y2="150" stroke="`#b91c1c`" stroke-width="3" />  
<polygon points="260,162 254,149 266,149" fill="`#b91c1c`" />  
<text x="60" y="182" text-anchor="middle" font-size="13" fill="`#1d4ed8`">N_A</text>  
<text x="460" y="182" text-anchor="middle" font-size="13" fill="`#1d4ed8`">N_B</text>  
<text x="160" y="180" text-anchor="middle" font-size="13" fill="`#b91c1c`">box 294 N</text>  
<text x="260" y="180" text-anchor="middle" font-size="13" fill="`#b91c1c`">beam 196 N</text>  
<line x1="60" y1="207" x2="460" y2="207" stroke="`#111111`" />  
<path d="M60 202V212 M160 202V212 M260 202V212 M460 202V212" stroke="`#111111`" />  
<text x="60" y="229" text-anchor="middle" font-size="12" fill="`#111111`">0</text>  
<text x="160" y="229" text-anchor="middle" font-size="12" fill="`#111111`">1.0 m</text>  
<text x="260" y="229" text-anchor="middle" font-size="12" fill="`#111111`">2.0 m</text>  
<text x="460" y="229" text-anchor="middle" font-size="12" fill="`#111111`">4.0 m</text>  
</svg>

**Step 1: choose the pivot.** Put it at A. $N_A$ then has zero lever arm and drops out of the torque equation, leaving one unknown.

**Step 2: torques about A.** Weights twist clockwise (negative) and $N_B$ twists counterclockwise (positive).

$$
-(1.0)(294) - (2.0)(196) + (4.0)N_B = 0 \;\Rightarrow\; N_B = 171.5\text{ N}
$$

**Step 3: vertical forces.** This gives the other unknown.

$$
N_A + 171.5 - 294 - 196 = 0 \;\Rightarrow\; N_A = 318.5\text{ N}
$$

**Step 4: sense check.** The box is nearer A, so A should carry more. It does. The supports do *not* simply share the weight equally.

#### The pivot does not have to be a hinge

A common belief is that torques must be measured about a real hinge or support. Test it by solving the same beam about B:

$$
-(4.0)N_A + (3.0)(294) + (2.0)(196) = 0 \;\Rightarrow\; N_A = 318.5\text{ N}
$$

Now use the point under the box, where there is no support at all:

$$
-(1.0)(318.5) - (1.0)(196) + (3.0)(171.5) = 0 \;\checkmark
$$

**Why any point works:** nothing is turning about *any* point. In algebra, moving the pivot changes the total torque only by (shift distance) × (net force), and the net force is zero.

So pick the pivot for convenience: **put it where the lines of action of the most unknown forces cross.** A second pivot gives a useful check, but never a fourth independent equation.

#### Worked Example 2: the tipping point

Move support B inward to $x = 3.0$ m. A 30 kg child walks right, past B. How far can the child go before the beam tips?

**Key idea:** support A can only *push up*. It cannot pull the beam down. As the child moves out, $N_A$ shrinks. The tipping point is where $N_A = 0$.

**Pivot at B**, which removes the unknown $N_B$. The beam's weight acts 1.0 m left of B. The child is $d$ metres right of B.

$$
-(3.0)N_A + (1.0)(196) - d\,(294) = 0
$$

**Set $N_A = 0$:** $d = 196/294 = 0.67$ m, so the child can reach $x = 3.67$ m.

Beyond that point the equation demands a negative $N_A$. That is the mathematics telling you the support would have to pull, so the beam lifts off A.

#### Worked Example 3: a ladder

A uniform 12 kg ladder, 5.0 m long, leans on a frictionless wall (it can only push straight out). Its base is on a rough floor, 3.0 m from the wall, with $\mu_s = 0.40$. Does it hold?

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 350" width="440" role="img">  
<title>Extended free-body diagram of a leaning ladder (svg_diagram)</title>  
<rect x="0" y="0" width="440" height="350" fill="`#ffffff`" />  
<text x="220" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Ladder: extended free-body diagram (svg_diagram)</text>  
<line x1="40" y1="293" x2="340" y2="293" stroke="`#777777`" stroke-width="3" />  
<line x1="283" y1="40" x2="283" y2="293" stroke="`#777777`" stroke-width="3" />  
<line x1="100" y1="290" x2="280" y2="50" stroke="`#111111`" stroke-width="6" />  
<line x1="280" y1="50" x2="220" y2="50" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="208,50 221,44 221,56" fill="`#1d4ed8`" />  
<line x1="100" y1="290" x2="100" y2="224" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="100,212 94,225 106,225" fill="`#1d4ed8`" />  
<line x1="100" y1="290" x2="155" y2="290" stroke="`#15803d`" stroke-width="4" />  
<polygon points="168,290 154,283 154,297" fill="`#15803d`" />  
<line x1="190" y1="170" x2="190" y2="222" stroke="`#b91c1c`" stroke-width="3" />  
<polygon points="190,235 184,221 196,221" fill="`#b91c1c`" />  
<text x="210" y="42" font-size="13" fill="`#1d4ed8`">N_w</text>  
<text x="66" y="220" font-size="13" fill="`#1d4ed8`">N_f</text>  
<text x="166" y="278" font-size="13" fill="`#15803d`">f</text>  
<text x="198" y="232" font-size="13" fill="`#b91c1c`">117.6 N</text>  
<text x="190" y="325" text-anchor="middle" font-size="13" fill="`#111111`">3.0 m (base to wall)</text>  
<text x="293" y="170" font-size="13" fill="`#111111`">4.0 m high</text>  
</svg>

**Step 1: find the geometry.** By Pythagoras, the top is $\sqrt{5^2-3^2}=4.0$ m high. The centre of mass is halfway up, at $(1.5, 2.0)$.

**Step 2: forces.** Friction $f$ points toward the wall, because the base would otherwise slide away from it.

$$
\sum F_x:\; f - N_w = 0 \qquad \sum F_y:\; N_f - 117.6 = 0
$$

**Step 3: torques about the base.** This removes both $N_f$ and $f$. The wall force has $F_x=-N_w$ at height $y=4.0$, so $-yF_x = +4.0N_w$.

$$
-(1.5)(117.6) + (4.0)N_w = 0 \;\Rightarrow\; N_w = 44.1\text{ N} = f
$$

**Step 4: assume it sticks, then test.** The most friction available is $\mu_s N_f = 0.40 \times 117.6 = 47.0$ N. We need only 44.1 N, so **the ladder holds**.

#### The procedure

```mermaid
flowchart TD
    A["Choose the rigid body"] --> B["Draw each force where it acts"]
    B --> C{"More unknowns than useful equations?"}
    C -- Yes --> D["Look for a limit condition; otherwise deformation model needed"]
    D -- Limit found --> E
    C -- No --> E["Pivot where most unknown force lines cross"]
    E --> F["Torque equation, then force equations"]
    F --> G["Test limits: push-only supports, friction maximum"]
    G --> H["Check with a second pivot"]
```

---

### Faded Example

> [!question] How high can the painter climb?  
> A 60 kg painter (weight 588 N) climbs the ladder from Worked Example 3. When the painter is a distance $s$ *along the ladder*, their position is $(0.6s,\; 0.8s)$. Find the value of $s$ at which the ladder is about to slip.
>
> 1. Vertical forces: $N_f = $ ______
> 2. Maximum friction: $f_{max} = $ ______
> 3. Torques about the base: -(1.5)(117.6) - (\text{______})(588) + \text{______} = 0
> 4. At the slipping point, $N_w = f = $ ______
> 5. Solve: $s = $ ______

> [!check]- Answer & Why
>
> 1. $N_f = 117.6 + 588 = 705.6$ N. The floor now supports both weights.
> 2. $f_{max} = 0.40 \times 705.6 = 282.2$ N. It must be recalculated, because $N_f$ changed.
> 3. The blanks are $0.6s$ and $4.0N_w$. A vertical force's lever arm is its *horizontal* distance from the pivot, so it is $0.6s$, not $s$.
> 4. $N_w = f_{max} = 282.2$ N. "About to slip" means friction is at its limit.
> 5. $-176.4 - 352.8s + 1128.96 = 0$, so $s = 2.70$ m.
>
> The painter can climb just over halfway. Higher up, their clockwise torque grows, so the wall must push harder, and friction must match that push.

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Beam on **three** vertical supports | Only two useful equations ($\sum F_y$, $\sum\tau$) for three unknowns | A model of how the beam and supports deform is needed |
| Ladder with a **rough** wall too | Four unknown forces, three equations | At the slipping point, both friction limits add equations; below it, deformation matters |
| Push-only support comes out **negative** | It cannot pull | It has lost contact; the object is tipping |
| Hinge component comes out **negative** | Nothing is broken; a hinge can push or pull | The force points opposite to your drawn arrow |
| Object is accelerating | It is not static, and $\sum F = 0$ may fail | Do not use this procedure |
| Object bends a lot | Lever arms change under load | Use the bent shape, which needs a deformation model |

"Three equations" is a maximum for a flat rigid body. It is not a promise that every setup with three unknowns can be solved: forces that are all parallel leave you only two useful equations.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: a hanging sign  
> A uniform 10 kg beam, 3.0 m long, sticks out horizontally from a wall, attached by a hinge. A cable runs from the far end up to the wall, making $30^\circ$ with the beam. A 15 kg sign hangs 2.0 m from the hinge. Find the cable tension and the horizontal and vertical hinge forces. Check your answer with a second pivot.

> [!check]- Answer & Why  
> **Setup.** Take $+x$ away from the wall and $+y$ up. The weights are 98 N at 1.5 m and 147 N at 2.0 m. The unknowns are $T$, $H_x$ and $H_y$.
>
> **Pivot at the hinge**, which removes $H_x$ and $H_y$:
>
> $$
> (3.0)(T\sin30^\circ) - (1.5)(98) - (2.0)(147) = 0 \Rightarrow T = 294\text{ N}
> $$
>
> **Horizontal:** $H_x - 294\cos30^\circ = 0$, so $H_x = 255$ N, away from the wall.
>
> **Vertical:** $H_y + 294\sin30^\circ - 98 - 147 = 0$, so $H_y = 98$ N, upward.
>
> **Check about the far end:** $-(3.0)(98) + (1.5)(98) + (1.0)(147) = 0$ ✓
>
> **Why the tension exceeds the total load (245 N):** only the vertical part of the cable force, 147 N, holds weight up. Its horizontal part squeezes the beam into the wall, and the hinge pushes back.

> [!question] Problem 2 (transfer): tip or slide?  
> A 40 kg crate is 0.60 m wide and 1.20 m tall, with its mass spread evenly. You push horizontally on one side at a height of 1.0 m, slowly increasing the push. With $\mu_s = 0.50$, does the crate slide or tip first? Below what push height would it slide instead?

> [!check]- Answer & Why  
> **Sliding limit.** Here $N = mg = 392$ N, because no other force has a vertical part. Sliding needs $P = 0.50 \times 392 = 196$ N.
>
> **Tipping limit.** The floor touches the whole base, and its normal force can act anywhere along it. As you push harder, that point moves toward the far edge. At tipping it is *at* the edge. Pivot there, which removes both $N$ and friction:
>
> $$
> -(1.0)P + (0.30)(392) = 0 \Rightarrow P = 118\text{ N}
> $$
>
> (This takes the push as left to right, with counterclockwise positive.)
>
> **It tips first**, since 118 N is less than 196 N.
>
> **Critical height:** the two limits are equal when $196h = (0.30)(392)$, so $h = 0.60$ m. Push below 0.60 m and the crate slides.
>
> **Why this is the same method as the beam:** tipping is again the point where the supporting contact can no longer shift or pull to supply the torque needed.

**Pass standard:** both problems solved without looking back, with a diagram showing where each force acts.

---

### Retention Anchors

**Decision triggers**

- "At rest" and "forces at different places" → draw an extended free-body diagram.
- "About to tip" → the force at the lifting support is zero.
- "About to slip" → friction equals $\mu_s N$.
- Too many unknowns in one equation → move the pivot.

**Invariants**

- $\sum F_x = 0$, $\sum F_y = 0$ and $\sum\tau = 0$ must all hold.
- If the forces balance and torques vanish about one point, they vanish about every point.
- Weight acts at the centre of mass when $g$ is uniform.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Forces cancel, so it can't turn" | Remember the steering wheel: check torque separately |
| "The pivot must be the hinge" | Any point works, even one in empty space |
| "Each support takes half" | Solve for each; load position matters |
| Using distance along a ladder as the lever arm | Use the distance *perpendicular* to the force |
| "Friction is $\mu_s N$" | Static friction is only *as large as needed*, up to that limit |
