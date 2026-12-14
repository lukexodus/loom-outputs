## Which Tool: Forces or Energy?

### Advance Organizer

**Goal.** Given a mechanics scenario you have never seen, you will decide *before calculating* which principle applies, check that its conditions hold, and then chain two principles together when one is not enough. Your showcase problem is a cart on a roller-coaster loop.

**Two quick refreshers.**

- *Circular-Motion Dynamics (ch03.it04):* "centripetal force" is not a new force. It is the sum of the real forces along the inward (radial) axis, and that sum equals $m v^2/r$.
- *Friction and the Full Energy Ledger (ch04.it05):* when friction acts, the energy books must include thermal energy ($f_k \times$ sliding distance) and any external work.

**When this procedure applies.** Use it whenever a problem could plausibly be attacked with more than one tool. That is nearly every problem in this chapter and every problem you will meet from here on.

**Two new ideas in this unit.**

1. **Cue-based model selection:** reading the *wording* and *givens* of a problem to name the right principle and check its conditions first.
2. **Chaining energy with a radial force equation:** using a force equation at one point to get a speed, then using energy to connect that speed to another point.

---

> [!question] Entry Prediction  
> A frictionless cart is released from rest on a track that leads into a vertical circular loop of radius $r$. A student argues: "To get over the top, the cart only needs to *just reach* the top, where its speed is zero. The top is at height $2r$, so releasing it from $h = 2r$ is enough."
>
> Predict: does the cart make it around the loop if released from exactly $h = 2r$? If not, where does it go wrong?

> [!check]- Answer & Why  
> **No.** Released from $h = 2r$, the cart would arrive at the top with $K = 0$. That is energy-consistent, but it ignores what the *track* needs. A cart on the inside of a loop is held to the circle only because the track pushes it inward. A cart with nearly zero speed at the top cannot follow a circle of radius $r$: gravity alone would accelerate it straight down faster than the circle curves, so it would leave the track before reaching the top. The correct release height is $h = 2.5\,r$, which you will derive below. The student used energy, a valid tool, but skipped the force condition that sets the minimum speed.

---

### Conceptual Why + Worked Example

#### Why two tools exist, and what each one can and cannot do

|  | **Forces:** $\Sigma\vec F = m\vec a$ | **Energy:** $K_i + U_i = K_f + U_f$ |
| --- | --- | --- |
| **Describes** | One *instant* | A change between *two snapshots* |
| **Gives you** | Forces, acceleration | Speed, height, spring compression |
| **Conditions** | Inertial frame; point-particle model | Only conservative forces do work (gravity, spring). Other forces, such as a frictionless track's normal force, must be perpendicular to the motion so they do zero work. |
| **Weakness** | Along a curved track the force changes size and direction every instant, so the acceleration is never constant and you cannot use it to link two far-apart points | It cannot tell you any force. Energy bookkeeping has no entry for $N$ or $T$. |

The weaknesses are complementary. That is why the powerful move is to **chain** them: a force equation at one point can give a speed, and energy can carry that speed to another point.

The normal force does zero work on a frictionless track because work is force $\times$ displacement *parallel to the force* (the dot product as a projection). The normal force points perpendicular to the surface. The displacement is along the surface. The projection of one onto the other is zero.

#### The selection procedure

```mermaid
flowchart TD
  A["Read the problem: what is asked and what is given?"] --> W{"Limit phrase present: minimum, just barely, loses contact, stays taut?"}
  W -- Yes --> X["Convert phrase to N = 0 or T = 0. Write the radial equation at that point. Solve for the speed there."]
  X --> Y["Link that speed to the start or end with energy"]
  W -- No --> B{"Asks for a force or acceleration at one instant?"}
  B -- Yes --> F["Forces: radial and tangential ΣF = ma at that point. If speed is unknown, get it from energy first."]
  B -- No --> C{"Asks for speed, height or compression between two positions?"}
  C -- Yes --> D{"Do only gravity and springs do work? Other forces perpendicular to motion?"}
  D -- Yes --> E["Energy: K_i + U_i = K_f + U_f"]
  D -- No --> G["Energy ledger: add thermal energy and external work"]
  C -- No --> H["Re-read the problem and redraw the situation"]
```

#### Worked example: minimum release height for a loop

**Problem.** A frictionless cart of mass $m = 2.0\ \text{kg}$ is released from rest at height $h$ above the bottom of a vertical loop of radius $r = 5.0\ \text{m}$. Find the smallest $h$ for which the cart stays on the track all the way round.

**Step 1: Name the cue.** "Smallest $h$ for which it *stays on the track*" is a limit phrase. Staying on the track means the track still pushes on the cart, so the limiting case is the track pushing with zero force: $N = 0$.

**Step 2: Check the conditions.** The track is frictionless, so only gravity does work. $N$ is perpendicular to the motion, so it does zero work. Energy is allowed between any two points. The radial force equation holds at an instant at any point on the circle.

**Step 3: Force equation at the top.** Take the radial axis pointing toward the centre. At the top, the centre is *below* the cart, so "inward" means down. The cart is inside the loop, so the track is above it and pushes it *down*. Weight also points down. Both forces point inward:

$$
mg + N = \frac{m v_{top}^2}{r}
$$

The track can only push, so $N \ge 0$. The smallest speed corresponds to $N = 0$:

$$
mg = \frac{m v_{top}^2}{r} \;\Rightarrow\; v_{top}^2 = g r = (9.8)(5.0) = 49\ \text{m}^2/\text{s}^2, \quad v_{top} = 7.0\ \text{m/s}
$$

The mass cancelled. The minimum speed at the top is **not zero**. It is $\sqrt{gr}$.

**Step 4: Energy from release to the top.** Choose $U = 0$ at the bottom of the loop. Release: $K_i = 0$, $U_i = mgh$. Top (height $2r$): $K_f = \tfrac12 m v_{top}^2$, $U_f = mg(2r)$.

$$
mgh = mg(2r) + \tfrac12 m v_{top}^2 \;\Rightarrow\; h = 2r + \frac{v_{top}^2}{2g}
$$

$$
h = 10 + \frac{49}{19.6} = 10 + 2.5 = 12.5\ \text{m} = 2.5\,r
$$

**Step 5: Check.** Units: metres. Sensible: $h > 2r$, so there is leftover kinetic energy at the top, as required.

**Step 6: Chain the other way (energy to force).** What does the track push with at the *bottom*? Energy first: $mgh = \tfrac12 m v_b^2 \Rightarrow v_b^2 = 2gh = 2(9.8)(12.5) = 245\ \text{m}^2/\text{s}^2$. At the bottom, inward is *up*, and $N$ points up while $mg$ points down:

$$
N - mg = \frac{m v_b^2}{r} \;\Rightarrow\; N = m\left(g + \frac{v_b^2}{r}\right) = 2.0\,(9.8 + 49) \approx 118\ \text{N}
$$

That is $6mg$, since $mg = 19.6$ N. The normal force is **not** equal to $mg$ here, because the cart is accelerating inward.

(svg_diagram) The two force pictures, side by side. Note that "inward" flips direction between top and bottom:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 310" width="440" height="310" role="img" aria-label="(svg_diagram) Free-body forces on a cart at the top and bottom of a vertical loop">  
 <title>(svg_diagram) Forces at the top and bottom of the loop; inward direction flips</title>  
 <g fill="none" stroke="currentColor" stroke-width="2">  
 <circle cx="220" cy="155" r="90" />  
 <line x1="220" y1="155" x2="220" y2="155" stroke-width="4" />  
 </g>  
 <text x="228" y="160" font-size="12" fill="currentColor">centre</text>  
   
 <circle cx="220" cy="65" r="6" fill="currentColor" />  
 <g stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#ah)">  
 <line x1="208" y1="65" x2="208" y2="105" />  
 <line x1="232" y1="65" x2="232" y2="105" />  
 </g>  
 <text x="120" y="50" font-size="13" fill="currentColor">Top: N and mg both point down (inward)</text>  
 <text x="150" y="122" font-size="12" fill="currentColor">N</text>  
 <text x="240" y="122" font-size="12" fill="currentColor">mg</text>  
   
 <circle cx="220" cy="245" r="6" fill="currentColor" />  
 <g stroke="currentColor" stroke-width="2" fill="none" marker-end="url(#ah)">  
 <line x1="208" y1="245" x2="208" y2="190" />  
 <line x1="232" y1="245" x2="232" y2="285" />  
 </g>  
 <text x="150" y="212" font-size="12" fill="currentColor">N (larger)</text>  
 <text x="240" y="275" font-size="12" fill="currentColor">mg</text>  
 <text x="110" y="302" font-size="13" fill="currentColor">Bottom: N up (inward) exceeds mg down</text>  
</svg>

---

### Faded Example

**Problem.** A small ball of mass $0.50\ \text{kg}$ is swung on a light string of length $0.80\ \text{m}$ in a *vertical* circle. What is the smallest speed it can have at the *bottom* so that the string stays taut all the way round? The first steps are done for you. Fill in the rest.

**Step 1 (given).** Cue: "smallest speed … string stays taut" is a limit phrase. The limiting case is $T = 0$ at the *top*, because that is where the string is least needed to hold the ball in the circle.

**Step 2 (given).** Conditions: gravity is the only force that does work (tension is along the string, perpendicular to the ball's motion), so energy is allowed.

**Step 3 (your turn).** Write the radial equation at the top with $T = 0$ and solve for $v_{top}^2$ in terms of $g$ and $r$.

**Step 4 (your turn).** Write the energy equation from the bottom to the top, with $U = 0$ at the bottom, and solve for $v_{bottom}^2$.

**Step 5 (your turn).** Substitute numbers and give $v_{bottom}$. Check the units.

> [!question] Faded Example: attempt Steps 3 to 5 before opening the key  
> What is $v_{bottom}$? What is the ratio $v_{bottom}^2 / (g r)$?

> [!check]- Answer & Why  
> **Step 3.** At the top, inward is down; both tension and weight point down: $T + mg = m v_{top}^2/r$. With $T = 0$: $v_{top}^2 = g r$.
>
> **Step 4.** $\tfrac12 m v_b^2 = \tfrac12 m v_{top}^2 + mg(2r)$. Cancel $m$ and multiply by 2: $v_b^2 = v_{top}^2 + 4gr = gr + 4gr = 5gr$.
>
> **Step 5.** $v_b^2 = 5(9.8)(0.80) = 39.2\ \text{m}^2/\text{s}^2$, so $v_b = \sqrt{39.2} \approx 6.3\ \text{m/s}$. The ratio is $5$.
>
> **Why this is right:** the force equation supplied the *condition* ($v_{top}^2 = gr$), and energy carried that speed down to the bottom. The same ratio, $v_b^2 = 5gr$, applies to any vertical circle with a string, regardless of mass.

---

### Boundary Conditions & Failure Modes

**The "equation passport" idea.** Having the right letters in an equation does not make it applicable. Before using any equation, state its conditions.

| Equation | Condition | Fails on the loop because… |
| --- | --- | --- |
| $v^2 = v_0^2 + 2a\Delta x$ | Acceleration is *constant* | On a circle, the acceleration's direction changes every instant, and on a loop its size changes too |
| $mgh$ as potential energy | $g$ is effectively constant (near Earth's surface) | Holds here; fine for a loop of a few metres |
| $K_i + U_i = K_f + U_f$ | Only conservative forces do work | Fails if friction acts: use the ledger from ch04.it05 |
| $N = mg$ | Zero vertical acceleration (flat, level, at rest or constant velocity) | Fails whenever the object accelerates, e.g. at the bottom of the loop, where $N = 6mg$ |
| $\Sigma F_{radial} = m v^2/r$ | Motion is *instantaneously* along a circle of radius $r$ | Fails once the cart leaves the track, because the path is no longer that circle |

**Misconception refuted: "the minimum speed at the top of a loop is zero."** Zero would require the support to hold the object on the circle with no motion, and a track that can only push inward cannot do that. Setting $N = 0$ in the radial equation gives the true minimum, $v^2 = gr$.

**The exception that proves the rule.** If the object rides on a rigid rod or inside a tube that can push both ways, $N$ can be negative (outward), and the object can reach the top with almost zero speed. "Zero speed" is correct only when the support can push in both directions. A string or an open track cannot.

**What energy cannot do:** give $N$ or $T$ at any point. **What force equations cannot do:** link two distant points on a curved path without knowing the speed. Each tool's weakness is covered by the other.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem A: Unassisted  
> A frictionless cart of mass $0.20\ \text{kg}$ sits at rest on a horizontal track against a spring of stiffness $k = 400\ \text{N/m}$. The spring is compressed by $x$ and released. The cart slides along the track into a vertical loop of radius $r = 0.50\ \text{m}$. Find the smallest compression $x$ for which the cart stays on the track at the top.
>
> Before calculating, write: (i) the cue, (ii) the principle(s) you will use, and (iii) their conditions.

> [!check]- Answer & Why  
> **(i) Cue:** "smallest compression … stays on the track" is a limit phrase, so $N = 0$ at the top. **(ii)–(iii):** radial force equation at the top (instantaneous, circular path); then energy from the compressed spring to the top (valid: spring and gravity are conservative, the frictionless track's $N$ does no work).
>
> **Force at the top:** $mg = m v_{top}^2/r \Rightarrow v_{top}^2 = gr = (9.8)(0.50) = 4.9\ \text{m}^2/\text{s}^2$.
>
> **Energy** (take $U_g = 0$ on the horizontal track, spring energy $\tfrac12 k x^2$ at the start): $\tfrac12 k x^2 = mg(2r) + \tfrac12 m v_{top}^2$ $mg(2r) = (0.20)(9.8)(1.0) = 1.96\ \text{J}, \qquad \tfrac12 m v_{top}^2 = \tfrac12(0.20)(4.9) = 0.49\ \text{J}$ $\tfrac12 k x^2 = 2.45\ \text{J} \Rightarrow x^2 = \frac{2(2.45)}{400} = 0.01225\ \text{m}^2 \Rightarrow x \approx 0.11\ \text{m}$
>
> **Why:** a compression giving only $mg(2r) = 1.96$ J would leave zero speed at the top, and that is not enough. The extra $0.49$ J is exactly the kinetic energy the force condition demands.

> [!question] Problem B: Transfer to a new case  
> A car of mass $1200\ \text{kg}$ drives over the crest of a circular hill of radius $R = 40\ \text{m}$. At the top the car is on the *outside* of the circle, with the centre of the circle below it.
>
> (a) Decide which principle gives the speed at which the tires *just lose contact* with the road, and state its condition.  
> (b) Compute that speed.  
> (c) Explain in one sentence why the sign of $N$ in the radial equation differs from the loop's top.

> [!check]- Answer & Why  
> **(a)** "Just lose contact" is a limit phrase, so $N = 0$. Use the radial force equation at the crest (energy is not needed because the speed at the crest is the quantity being asked about).
>
> **(b)** Inward is *down* (toward the centre below). Weight points inward. The road pushes *up*, which is outward. So $mg - N = m v^2/R$. Setting $N = 0$ gives $v^2 = gR = (9.8)(40) = 392\ \text{m}^2/\text{s}^2$, so $v \approx 20\ \text{m/s}$ (about $71\ \text{km/h}$). Mass cancels: $1200$ kg is irrelevant.
>
> **(c)** On the loop's top the track is above the cart and pushes *down* (inward); on the hill the road is below the car and pushes *up* (outward), so $N$ subtracts from the inward sum instead of adding to it.
>
> **Why this matters:** the same condition, $N = 0 \Rightarrow v^2 = gr$, appears in both cases. The difference is only which way $N$ points relative to the inward axis. That is why you set the radial axis and signs *before* writing the equation.

---

### Retention Anchors

**Decision triggers**

- "Minimum", "just barely", "loses contact", "stays taut" $\Rightarrow$ set $N = 0$ or $T = 0$ and write the radial force equation at that point.
- "Find the force or tension at a point" $\Rightarrow$ radial force equation; get the speed from energy if it is not given.
- "Find speed or height between two positions on a curved path" $\Rightarrow$ energy (check that only conservative forces do work).
- Both a limit phrase *and* two separate positions $\Rightarrow$ chain: force equation for the speed at the limit point, then energy to link it to the other point.

**Invariants**

- "Inward" is the positive radial direction, and it flips between the top and bottom of a loop.
- A normal force or tension perpendicular to the motion does zero work.
- Mass cancels in both the loop's minimum-speed condition and the energy relation, so these results are independent of mass.

**Common error traps**

- Using $v_{top} = 0$ as the minimum speed. The correct minimum is $v^2 = gr$, which comes from $N = 0$.
- Using $N = mg$ on a curved path. At the bottom of a loop, $N = m(g + v^2/r)$.
- Applying constant-acceleration kinematics to circular motion. The acceleration direction changes continuously.
- Writing an equation because the letters match, without stating its conditions first.
- Reading a rod or tube as a string. A support that can push both ways changes the minimum speed at the top.
