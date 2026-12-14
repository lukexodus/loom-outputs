## Moment of Inertia: Where the Mass Sits

### Advance Organizer

**Where this fits.** In this chapter you have measured angles in radians, learned that a torque is a force times its perpendicular lever arm, and seen that a point on a spinning body has tangential acceleration $a_t = r\alpha$. All three are ingredients for a single question: *how hard is it to make something spin faster?*

**Quick refreshers** (you have met these already):

- **Second law (ch02.it02):** net force sets acceleration through $\Sigma F = ma$, so mass is the resistance to changing velocity.
- **Angular kinematics (ch06.it01):** angular acceleration $\alpha$ is how fast the spin rate changes, in rad/s², and a point at distance $r$ from the spin line has tangential acceleration $a_t = r\alpha$.
- **Torque (ch06.it02):** torque is force × perpendicular lever arm, signed by rotation sense, in N·m.

**The problem this unit solves.** In straight-line motion, mass tells you how much force a given acceleration costs. For spinning, you need the equivalent number, and a bare mass will not do. Two bodies with identical mass can need very different torques to spin up. Here is a map of what you know and what is missing:

| Straight-line world | Spinning world |
| --- | --- |
| force $F$ | torque $\tau$ |
| acceleration $a$ | angular acceleration $\alpha$ |
| mass $m$ (resistance to speeding up) | **? (this unit)** |

**Terms used below, defined now:**

- **Axis:** the fixed line a body turns about, like a hinge pin. In diagrams it points straight out of the page.
- **Rigid:** every piece keeps its distance from every other piece.
- **Light (massless) stick:** an idealisation. The stick holds the masses in place but contributes no mass of its own.
- **Tangential:** along the circular path at that instant, perpendicular to the line joining the piece to the axis.

---

> [!question] Entry Prediction  
> Two identical 0.50 kg clay balls are fixed on a light 1.0 m stick that is pivoted at its middle.
>
> - **Setup A:** balls 0.10 m either side of the pivot.
> - **Setup B:** balls at the two ends (0.50 m either side).
>
> You apply the same torque to each setup from rest. Commit to a prediction before reading on. Which setup gains spin faster? Is the difference tiny (about the same), modest (about 2×) or large (10× or more)?

> [!check]- Answer & Why  
> Setup A spins up faster, by a factor of **25**. The mass is the same in both, so mass alone cannot explain the difference. What changes is how far each ball sits from the axis. Below we derive that the torque needed scales with mass × (distance)², and $(0.50/0.10)^2 = 25$. If you guessed "about the same," you were using the mass-only picture from straight-line motion, which is the picture this unit replaces.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (Concrete): one ball on a stick

**Try it yourself.** Tape two coins near the middle of a ruler and twirl it about its centre. Then move the coins to the ends and twirl again. The ruler's mass has not changed, but the second twirl is far harder to start and to stop.

(svg_diagram) The same two balls, near the axis versus at the ends:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 255" width="100%" role="img" aria-label="(svg_diagram) Same stick and balls, near the axis versus at the ends">  
<title>(svg_diagram) Same light stick, same two 0.50 kg balls: near the axis (A) versus at the ends (B)</title>  
<text x="20" y="25" font-size="14" font-family="sans-serif" fill="currentColor">A: balls near the axis, r = 0.10 m, I = 0.010 kg·m²</text>  
<line x1="120" y1="60" x2="520" y2="60" stroke="currentColor" stroke-width="3" />  
<circle cx="280" cy="60" r="10" fill="`#c0504d`" />  
<circle cx="360" cy="60" r="10" fill="`#c0504d`" />  
<circle cx="320" cy="60" r="5" fill="`#2f6fb5`" />  
<line x1="320" y1="88" x2="360" y2="88" stroke="currentColor" stroke-width="1.5" />  
<line x1="320" y1="82" x2="320" y2="94" stroke="currentColor" stroke-width="1.5" />  
<line x1="360" y1="82" x2="360" y2="94" stroke="currentColor" stroke-width="1.5" />  
<text x="334" y="108" font-size="13" font-family="sans-serif" fill="currentColor">r</text>  
<text x="20" y="140" font-size="14" font-family="sans-serif" fill="currentColor">B: balls at the ends, r = 0.50 m, I = 0.25 kg·m²</text>  
<line x1="120" y1="175" x2="520" y2="175" stroke="currentColor" stroke-width="3" />  
<circle cx="120" cy="175" r="10" fill="`#c0504d`" />  
<circle cx="520" cy="175" r="10" fill="`#c0504d`" />  
<circle cx="320" cy="175" r="5" fill="`#2f6fb5`" />  
<line x1="320" y1="203" x2="520" y2="203" stroke="currentColor" stroke-width="1.5" />  
<line x1="320" y1="197" x2="320" y2="209" stroke="currentColor" stroke-width="1.5" />  
<line x1="520" y1="197" x2="520" y2="209" stroke="currentColor" stroke-width="1.5" />  
<text x="414" y="223" font-size="13" font-family="sans-serif" fill="currentColor">r</text>  
<text x="20" y="246" font-size="12" font-family="sans-serif" fill="currentColor">Blue dot = axis (points out of the page). Red = balls. Stick length 1.0 m, drawn to scale. "I" is defined below.</text>  
</svg>

**Worked Example 1: derive what one ball needs.** A ball of mass $m$ sits at distance $r$ from the axis on a light stick. A force $F$ pushes it perpendicular to the stick (along its circular path). Take counter-clockwise as positive.

1. **Second law along the path:** $F = m\,a_t$. The ball moves on a circle, and the push along its path is what changes its speed. The stick supplies the inward pull that keeps it on the circle, but that is a separate, radial matter.
2. **Rim relation:** $a_t = r\alpha$. A ball farther out must change its speed faster to keep up with the same spin-up.
3. **Substitute step 2 into step 1:** $F = m\,r\,\alpha$.
4. **Torque is force × lever arm.** The push is perpendicular to the stick, so the lever arm is $r$:

$$
\tau = F\,r = (m\,r\,\alpha)\,r = m\,r^{2}\,\alpha
$$

```mermaid
flowchart LR
  A["Second law along the path: F = m·a_t"] --> C["F = m·r·α"]
  B["Rim relation: a_t = r·α"] --> C
  C --> D["Torque = F × lever arm r"]
  D --> E["τ = m r² α"]
```

**Numbers.** Take $m = 2.0$ kg, $r = 0.50$ m and $\alpha = 3.0$ rad/s².

- $a_t = r\alpha = 0.50 \times 3.0 = 1.5$ m/s².
- $F = m a_t = 2.0 \times 1.5 = 3.0$ N.
- $\tau = F r = 3.0 \times 0.50 = 1.5$ N·m.
- Check with the formula: $m r^2 \alpha = 2.0 \times 0.25 \times 3.0 = 1.5$ N·m ✓.

**Dimension check.** kg·m²·(1/s²) = kg·m²/s². A newton-metre is (kg·m/s²)·m = kg·m²/s², so the units match. (The radian is arc ÷ radius, a length ÷ a length, so it carries no unit of its own.)

**Why $r^2$ and not $r$?** Double the distance and two things happen. The ball must accelerate twice as hard along its path, so the force doubles. That doubled force also acts at twice the lever arm, so its torque is $2\times 2 = 4$ times as large.

> [!question] Faded Example 1  
> Same 2.0 kg ball, same $\alpha = 3.0$ rad/s², but now at $r = 1.00$ m. Fill in the blanks:
>
> 1. $F = m a_t$.
> 2. $a_t = (\;\_\_\;)\times\alpha = (\;\_\_\;)$ m/s².
> 3. $F = (\;\_\_\;)$ N, so $\tau = F r = (\;\_\_\;)$ N·m.
>
> How does this torque compare with the 1.5 N·m from Worked Example 1?

> [!check]- Answer & Why  
> 2. $a_t = r\alpha = 1.00 \times 3.0 = 3.0$ m/s².  
> 3. $F = 2.0 \times 3.0 = 6.0$ N, so $\tau = 6.0 \times 1.00 = 6.0$ N·m.
>
> This is **4 times** the earlier torque. The force doubled (6.0 N vs 3.0 N) and the lever arm doubled (1.00 m vs 0.50 m). Check: $m r^2 \alpha = 2.0 \times 1.00 \times 3.0 = 6.0$ ✓.

#### Step 2 (Representational): many balls, one shared $\alpha$

In a rigid body, every piece turns through the same angle in the same time, so every piece has the **same $\alpha$**. Each piece $i$ then needs its own torque $m_i r_i^2\alpha$. Add the pieces up. The shared $\alpha$ factors out:

$$
\text{torque the pieces collectively need} = \left(m_1 r_1^2 + m_2 r_2^2 + \dots\right)\alpha
$$

Here is the stick from the entry prediction, with a target of $\alpha = 4.0$ rad/s²:

| Setup | $r$ of each ball | $m r^2$ per ball | Sum over both balls | Torque needed at $\alpha = 4.0$ |
| --- | --- | --- | --- | --- |
| A (near) | 0.10 m | $0.50 \times 0.0100 = 0.0050$ | 0.010 kg·m² | 0.040 N·m |
| B (ends) | 0.50 m | $0.50 \times 0.250 = 0.125$ | 0.25 kg·m² | 1.0 N·m |

The ratio $0.25/0.010 = 25$ matches the prediction.

> [!question] Faded Example 2  
> A light stick carries a 1.0 kg ball at 0.30 m and a 0.50 kg ball at 0.60 m from the axis (same side, same axis). Work out the bracket $\sum m r^2$ and the torque needed for $\alpha = 2.0$ rad/s². Show each ball's $m r^2$ separately first.

> [!check]- Answer & Why
>
> - Ball 1: $1.0 \times 0.30^2 = 0.090$ kg·m².
> - Ball 2: $0.50 \times 0.60^2 = 0.50 \times 0.36 = 0.18$ kg·m².
> - Sum: $0.27$ kg·m². Torque needed: $0.27 \times 2.0 = 0.54$ N·m.
>
> The lighter ball contributes twice as much as the heavier one because it sits twice as far out and distance counts squared. Mass counts once, distance counts twice over.

#### Step 3 (Abstract): the rule

The bracket depends only on how the mass is arranged around the axis, so it gets a name, the **moment of inertia** $I$:

$$
I = \sum_i m_i\, r_i^{2}\qquad (\text{unit: kg·m}^2)
$$

where $r_i$ is the **perpendicular distance from the axis** to piece $i$, and the axis must always be stated.

With this name, the torque the pieces collectively need for a spin-up $\alpha$ is $I\alpha$. This unit uses that only as bookkeeping: how much torque a given $\alpha$ costs. The next unit turns it into the working law for rotation, with ropes, pulleys and external torques.

---

### First-Principles Mechanism & Misconceptions

**Why the formula looks like this.** Each piece resists a change in its spin for one reason only: Newton's second law makes it resist a change in velocity. The farther out a piece sits, the more its speed has to change for a given $\alpha$ (the rim relation), and the longer the lever arm on which its force acts. Mass supplies the second-law resistance once. Distance enters twice, giving $r^2$.

**Boundary conditions (when this model applies, and when it does not):**

- $I$ belongs to a **body and an axis together**. Change the axis and $I$ changes.
- $r$ is measured **perpendicular to the axis line**, not to a point or the body's centre. A ball high up on a vertical axis counts only by its horizontal distance from that line.
- A piece **on the axis** ($r = 0$) contributes nothing, however heavy.
- The "light stick" is an idealisation. A real stick has its own mass and adds its own terms to the sum.
- The model assumes a **rigid** body, so that all pieces share one $\alpha$.
- For continuous shapes, the sum becomes a sum over very many thin pieces. The resulting coefficients are given as **supplied data** below, not something to memorise.

#### Misconception 1: "Moment of inertia depends only on mass"

> [!question] Predict  
> Setup A and Setup B above hold the same total mass (1.0 kg of balls) on the same stick about the same axis. If $I$ depended only on mass, what would you expect for their torque requirements? What did the table actually give?

> [!check]- Answer & Why (Refute → Repair)  
> **Predicted by the mass-only idea:** identical $I$ and identical torque needs. **Observed:** $I = 0.010$ vs $0.25$ kg·m², a factor of 25, and the coin-on-ruler twirl feels it.
>
> **Repair:** $I = \sum m r^2$ has two ingredients, how much mass and **where it sits** relative to the axis. Mass is the weight of each term. The squared distance decides how much that term counts. In straight-line motion position does not matter, which is why mass alone worked there.

#### Misconception 2: "A body has a single moment of inertia"

> [!question] Predict  
> A uniform rod of mass $M$ and length $L$ can be spun about its middle or about one end (both axes perpendicular to the rod). Which axis is harder to spin about, and roughly by what factor? Estimate by chopping the rod into four equal pieces of mass $M/4$, treating each as a point at its own midpoint, and summing $m r^2$.

> [!check]- Answer & Why (Refute → Repair)  
> Measure $r$ from each axis to the middle of each piece, in units of $L$:
>
| Axis | Piece distances ($L$) | $r^2$ values ($L^2$) | Sum of $r^2$ | $I \approx \tfrac{M}{4}\times$ sum |
| --- | --- | --- | --- | --- |
| Centre | 3/8, 1/8, 1/8, 3/8 | 9/64, 1/64, 1/64, 9/64 | 20/64 | $0.078\,ML^2$ |
| End | 1/8, 3/8, 5/8, 7/8 | 1/64, 9/64, 25/64, 49/64 | 84/64 | $0.328\,ML^2$ |
>
> The end axis is harder by a factor of about 4. Supplied exact values for a thin uniform rod are $\tfrac{1}{12}ML^2$ about the centre and $\tfrac13 ML^2$ about the end (ratio exactly 4). Four pieces already land close, and thinner strips would converge on the exact values.
>
> **Repair:** the same rod, same mass, same shape, has different $I$ about different axes. Always write "$I$ **about** this axis." Why the end axis costs more: about the end, all the mass lies on one side and the far half sits up to $L$ away, while about the centre nothing is farther than $L/2$.

---

### Contrasting Cases

**Supplied data** (not for memorisation): for a body of mass $M$ and radius $R$ spun about an axis through its centre, $I = kMR^2$, where $k$ depends only on the shape. Take $M = 2.0$ kg and $R = 0.30$ m throughout, so $MR^2 = 0.18$ kg·m².

| Case | Where the mass sits relative to the axis | $k$ | $I = kMR^2$ | What it teaches |
| --- | --- | --- | --- | --- |
| **Hoop** (thin ring, axis through centre, perpendicular to the ring) | **All** at distance $R$ | 1 (derived below) | 0.18 kg·m² | The upper bound, since nothing is farther out |
| **Solid disc** (same axis) | Spread evenly from $0$ to $R$ | 1/2 (supplied) | 0.090 kg·m² | Mass near the axis lowers $I$ |
| **Solid sphere** (axis through a diameter) | Bulges around the axis, little far out | 2/5 (supplied) | 0.072 kg·m² | Even more of the mass is near the axis |
| *Non-example:* a 2.0 kg lump **on** the axis | $r = 0$ | 0 | 0 | Mass without distance adds nothing |

**Deriving the hoop.** Cut the ring into many tiny pieces of masses $\Delta m_1, \Delta m_2, \dots$. Each sits at distance $R$, so

$$
I = \sum \Delta m_i R^2 = R^2\sum \Delta m_i = MR^2.
$$

**Limit check.** If every piece of a body lies within distance $R$ of the axis, then every $r_i^2 \le R^2$, so $I \le MR^2$ and $k \le 1$. The hoop reaches this ceiling because it has no mass nearer in.

**Ranking recipe (same $M$, same $R$, same axis type):**

1. Confirm the axis is the same kind for each body.
2. Ask what fraction of each body's mass sits **far** from the axis.
3. More mass far out means larger $I$. Hoop > disc > solid sphere.

Mass alone ties all three at 2.0 kg, so the ranking shows the mass-only rule failing again.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, derive $\tau = m r^2\alpha$ for one ball of mass $m$ on a light stick, pushed perpendicular to the stick. Name each law or relation you use at each step.

> [!check]- Answer & Why
>
> 1. Second law along the path: $F = m a_t$.
> 2. Rim relation: $a_t = r\alpha$.
> 3. Substitute: $F = m r\alpha$.
> 4. Torque = force × perpendicular lever arm $r$: $\tau = F r = m r^2\alpha$.
>
> Two factors of $r$ appear for two different reasons: one from the rim relation (more force for the same $\alpha$) and one from the lever arm. That is why the dependence is squared.

> [!question] 2. Discrimination: which is "harder to spin"?  
> On the same light stick and axis, Ball P has mass 3.0 kg at 0.40 m and Ball Q has mass 1.0 kg at 0.80 m. Which gives the larger $I$? For the same $\alpha$, which needs more torque, and what is the ratio?

> [!check]- Answer & Why  
> $I_P = 3.0 \times 0.40^2 = 0.48$ kg·m²; $I_Q = 1.0 \times 0.80^2 = 0.64$ kg·m². The **lighter** ball Q has the larger $I$. Q needs more torque, and the ratio of torques equals the ratio of $I$: $0.64/0.48 \approx 1.33$ (P needs 0.75 of Q's torque). Tripling the mass multiplies its term by 3, but halving the distance divides it by 4, so distance wins.

> [!question] 3. Discrimination: rank by mass distribution  
> Four bodies share $M = 2.0$ kg and $R = 0.30$ m, each spun about an axis through its centre. Supplied coefficients: hoop 1, thin hollow sphere 2/3, solid disc 1/2, solid sphere 2/5. Rank them from largest to smallest $I$ and give one sentence of reasoning for the hollow sphere. Then find the torque the solid sphere needs for $\alpha = 10$ rad/s².

> [!check]- Answer & Why  
> Order: hoop (0.18) > hollow sphere (0.12) > disc (0.090) > solid sphere (0.072), all in kg·m². Hollow sphere: all of its mass is at distance $R$ from the *centre*, but only a belt around its equator is that far from the *axis*. The rest sits closer to the axis, so it falls below the hoop but above the filled shapes. Solid sphere torque: $\tau = 0.072 \times 10 = 0.72$ N·m. This works because the coefficient only ranks bodies sharing the same axis type and the same $M$ and $R$.

> [!question] 4. Novel transfer: one hoop, two axes  
> A thin hoop (bicycle rim, ignore spokes) has $M = 2.0$ kg and $R = 0.35$ m. (a) What torque is needed for $\alpha = 5.0$ rad/s² about its axle (axis through its centre, perpendicular to the hoop)? (b) The same hoop is flipped like a spinning coin about a **diameter**. Supplied: $I = \tfrac12 MR^2$ about a diameter. What torque is needed for the same $\alpha$? Explain in words why (b) is smaller.

> [!check]- Answer & Why  
> (a) $I = MR^2 = 2.0 \times 0.1225 = 0.245$ kg·m², so $\tau = 0.245 \times 5.0 \approx 1.2$ N·m.  
> (b) $I = \tfrac12 \times 0.245 = 0.1225$ kg·m², so $\tau \approx 0.61$ N·m.
>
> About the axle, every piece is a full $R$ from the axis. About a diameter, a piece's perpendicular distance from the axis line is $R$ times a number between 0 and 1. Pieces near the axis line contribute little, so the sum is smaller. Same hoop, different axis, different $I$.

> [!question] 5. Spiral link: second law and lever arm  
> A 2.0 kg ball is on a light stick at $r = 0.50$ m. A 4.0 N force pulls on the ball at 30° to the stick's own line (not perpendicular). (a) What is the lever arm and the torque? (b) Use $\tau = m r^2\alpha$ to find $\alpha$. (c) Confirm by applying $F = m a_t$ to the tangential part of the force.

> [!check]- Answer & Why  
> (a) Lever arm $= r\sin30° = 0.25$ m, so $\tau = 4.0 \times 0.25 = 1.0$ N·m.  
> (b) $m r^2 = 2.0 \times 0.25 = 0.50$ kg·m², so $\alpha = 1.0/0.50 = 2.0$ rad/s².  
> (c) The tangential component is $4.0\sin30° = 2.0$ N, so $a_t = 2.0/2.0 = 1.0$ m/s² and $\alpha = a_t/r = 2.0$ rad/s² ✓.
>
> The lever-arm picture and the second-law picture agree because the perpendicular component of the force is exactly the part that speeds the ball along its path. The component along the stick only stretches or compresses it and gives no torque.

---

### Retention Anchors

**Lean primitives**

- One ball: $\tau = m r^2\alpha$, from $F = m a_t$, $a_t = r\alpha$ and $\tau = F r$.
- Rigid body: all pieces share one $\alpha$, so the pieces collectively need $\left(\sum m_i r_i^2\right)\alpha$.
- Moment of inertia: $I = \sum m_i r_i^2$ **about a stated axis**, in kg·m².
- Shapes: $I = kMR^2$ with supplied $k$ (hoop 1, hollow sphere 2/3, disc 1/2, solid sphere 2/5). If everything lies within $R$ of the axis, $k \le 1$.

**Causal edges**

- Mass farther from the axis → bigger $r^2$ weight → larger $I$ → more torque for the same $\alpha$.
- Doubling $r$ quadruples that piece's contribution (force doubles, and acts at twice the lever arm).
- Changing the axis changes every $r_i$, hence $I$.
- Mass on the axis ($r = 0$) contributes zero.

**Refuted misconceptions**

- ✗ "$I$ depends only on mass." ✓ It depends on mass **and where it sits**, via $m r^2$.
- ✗ "A body has one $I$." ✓ It has one $I$ **per axis** (rod: $\tfrac{1}{12}ML^2$ about its centre, $\tfrac13ML^2$ about its end).

**Next:** ch06.it05 uses $I$ to build the working law of rotational dynamics and applies it to pulleys that have mass.
