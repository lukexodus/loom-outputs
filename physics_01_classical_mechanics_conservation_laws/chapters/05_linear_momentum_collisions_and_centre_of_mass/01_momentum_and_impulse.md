## Momentum and Impulse

### Advance Organizer

**Where this fits.** In earlier units you used $\Sigma F = ma$ to find how an object's velocity changes when forces act on it. You also used work, force × *distance*, to find how its kinetic energy changes. This unit asks a different question about the same push: what does it do when you count it over *time* instead of over distance?

**The problem it solves.** Collisions (a car hitting a wall, a bat hitting a ball, a foot landing on the ground) last only a few thousandths of a second. The force changes wildly during that time and cannot be measured directly. Momentum and impulse let you skip the messy middle. You know the state before and after, and you get what the force must have added up to.

**Three new ideas (budget):**

1. **Momentum**, $\vec p = m\vec v$: a vector measuring "how much motion" an object carries.
2. **Impulse**: the area under a force–time graph.
3. **Impulse equals $\Delta p$**: the area equals the change in momentum.

```mermaid
flowchart LR
  A["Net force F acts on object"] --> B["Force is applied for a contact time Δt"]
  B --> C["Impulse J = area under F–t graph"]
  C --> D["Impulse equals change in momentum Δp = p_final − p_initial"]
  D --> E["Same Δp + longer Δt → smaller average force"]
```

---

> [!question] Entry Prediction  
> A crash-test dummy moving at 10 m/s must be brought to a complete stop. In Crash 1 it hits a rigid dashboard and stops in 0.02 s. In Crash 2 an airbag stops it in 0.20 s. The dummy starts at the same speed and ends at rest in both crashes.  
> **Commit to a prediction:** compared with Crash 1, is the *average force* on the dummy in Crash 2 (a) the same, (b) about 10× smaller, or (c) about 10× larger?
>
> > [!check]- Answer & Why  
> > **(b) about 10× smaller.** The dummy's velocity change is identical in both crashes, so the *total push* required to stop it is identical. The airbag only spreads that same total push over a time 10× longer. A push of fixed total size spread over 10× more time means 10× less force at each moment, on average. The rest of this unit makes "total push" precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — one scenario with numbers

**Pre-training the new words.**

- **Vector**: a quantity with a size *and* a direction, which can be positive or negative once you pick a positive direction. Velocity is one.
- **Contact time** $\Delta t$: how long the colliding objects actually touch.
- **Average force**: the single constant force that would do the same total job over the same contact time.

**Momentum** is mass times velocity:

$$
\vec p = m\vec v
$$

It points the way the object moves. Its unit is kg·m/s, since mass is in kg and velocity is in m/s.

**Worked Example A: the dummy.** Mass $m = 50$ kg, initial speed 10 m/s, ending at rest.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Choose + = the dummy's direction of travel. | Momentum is a vector, so signs need a frame. |
| 2 | $p_i = 50 \times (+10) = +500$ kg·m/s | Initial momentum: mass × signed velocity. |
| 3 | $p_f = 50 \times 0 = 0$ | At rest means zero velocity, so zero momentum. |
| 4 | $\Delta p = p_f - p_i = 0 - 500 = -500$ kg·m/s | Change = final − initial. The negative sign says the change points backward, against the motion. |
| 5 | Why does $\Delta p$ relate to force? Newton's second law says $F = ma$. With constant force over $\Delta t$, $a = \Delta v/\Delta t$, so $F = m\Delta v/\Delta t = \Delta p/\Delta t$. | The mass is constant, so $m\Delta v = \Delta p$. |
| 6 | Dashboard, $\Delta t = 0.02$ s: $F_{avg} = -500/0.02 = -25{,}000$ N | Negative means the force pushes backward on the dummy. |
| 7 | Airbag, $\Delta t = 0.20$ s: $F_{avg} = -500/0.20 = -2{,}500$ N | Same $\Delta p$, 10× the time, so 1/10 the force. |

For scale, the dummy's weight is $mg \approx 490$ N. The dashboard force is about 51× its weight and the airbag force about 5×. The units also check out: N·s = (kg·m/s²)·s = kg·m/s, the same unit as momentum.

*Idealisation:* during the very short contact, the stopping force is far larger than the weight, so we ignore weight here.

#### Step 2: Representational — the force–time graph

Plot the stopping force against time for both crashes. For simplicity I drew each as a triangle, rising to a peak and falling back to zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 230" role="img" aria-label="Force versus time (svg_diagram)" width="100%" style="max-width:560px">  
 <title>F–t graph (svg_diagram): hard stop is tall and narrow, airbag is low and wide, both enclose the same area of 500 N·s</title>  
 <line x1="50" y1="170" x2="470" y2="170" stroke="currentColor" stroke-width="1.5" />  
 <line x1="50" y1="170" x2="50" y2="15" stroke="currentColor" stroke-width="1.5" />  
 <text x="470" y="190" font-size="11" text-anchor="end" fill="currentColor">time (s)</text>  
 <text x="12" y="20" font-size="11" fill="currentColor">|F| (N)</text>  
 <polygon points="50,170 70,20 90,170" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
 <text x="95" y="40" font-size="11" fill="currentColor">Dashboard: peak 50,000 N, lasts 0.02 s, area 500 N·s</text>  
 <polygon points="50,170 250,155 450,170" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-dasharray="5 3" />  
 <text x="250" y="145" font-size="11" text-anchor="middle" fill="currentColor">Airbag: peak 5,000 N, lasts 0.20 s, area 500 N·s</text>  
 <text x="50" y="200" font-size="10" text-anchor="middle" fill="currentColor">0</text>  
 <text x="250" y="200" font-size="10" text-anchor="middle" fill="currentColor">0.10</text>  
 <text x="450" y="200" font-size="10" text-anchor="middle" fill="currentColor">0.20</text>  
</svg>

Check the areas. A triangle's area is ½ × base × height:

- Dashboard: ½ × 0.02 × 50,000 = **500**
- Airbag: ½ × 0.20 × 5,000 = **500**

The shapes are completely different, but the areas match. That matches your earlier rule that **change = signed area under a rate graph**. Here the "rate" is force and the horizontal axis is time.

*Caveat:* triangles are my assumption. The area (500) is forced by the physics, but real force curves have other shapes, so the peak heights shown are illustrative.

#### Step 3: Abstract — the invariant rule

Cut the contact time into thin strips of width $dt$. In each strip the force is nearly constant, so by the second law $F\,dt = m\,dv$. Summing all strips gives:

$$
\underbrace{\int F\,dt}_{\text{area under the F–t graph}} = \Delta p
$$

The area is called the **impulse**, $J$. Its unit is N·s, which equals kg·m/s.

$$
J = \Delta p = p_f - p_i = m v_f - m v_i
$$

For a constant force this is $F\,\Delta t = \Delta p$. For a varying force, $F_{avg}$ means total area ÷ $\Delta t$.

*Condition:* $J$ here means the **net** force's impulse, and the mass is constant. If a force is balanced by another, it adds nothing to $\Delta p$.

#### Step 4: Faded practice

**Faded Example 1: area to velocity.** A 2 kg cart on a frictionless track starts at rest. A net force rises steadily from 0 to 40 N over 0.15 s, then falls steadily to 0 at 0.30 s. *Step 1 is done for you:* the F–t graph is a triangle with base 0.30 s and height 40 N.

> [!question] Complete steps 2–4  
> 2. Find the impulse (area).  
> 3. Convert impulse into $\Delta p$.  
> 4. Find the final speed.
>
> > [!check]- Answer & Why  
> > 2. Area = ½ × 0.30 × 40 = **6 N·s**.  
> > 3. $\Delta p = J = 6$ kg·m/s. The cart began at rest ($p_i = 0$), so $p_f = 6$ kg·m/s.  
> > 4. $v_f = p_f/m = 6/2 = $ **3 m/s**, in the direction of the force.  
> > *Why it works:* the area under the force–time graph is the total "push over time", and dividing by mass converts that total push into a velocity change, exactly as in the second law.

**Faded Example 2: a bounce.** A tennis ball (0.058 kg) arrives at 30 m/s and leaves in the *opposite* direction at 40 m/s. Contact lasts 0.005 s. *Steps 1–2 are done:* take the incoming direction as +. Then $p_i = 0.058 \times (+30) = +1.74$ kg·m/s.

> [!question] Complete steps 3–5  
> 3. Find $p_f$ (watch the sign).  
> 4. Find $\Delta p$.  
> 5. Find the average force and say which way it points.
>
> > [!check]- Answer & Why  
> > 3. $p_f = 0.058 \times (-40) = -2.32$ kg·m/s. The ball moves in the − direction, so its velocity is negative.  
> > 4. $\Delta p = -2.32 - 1.74 = $ **−4.06 kg·m/s**.  
> > 5. $F_{avg} = -4.06 / 0.005 \approx $ **−812 N**, pointing opposite to the incoming direction.  
> > *Why the size is bigger than 1.74:* the ball does not just stop, it reverses. Its momentum must go from +1.74 down through zero and out to −2.32, which takes a larger total push than merely stopping.

---

### First-Principles Mechanism & Misconceptions

#### The causal "why"

An object's velocity changes only while a net force acts, and by $\Sigma F = ma$ the size of the change depends on *both* how hard and for how long. Momentum bookkeeping says the same thing with the time dependence built in.

**Boundary conditions (when this model works):**

- It uses $p = mv$ with **constant mass** for the object you picked.
- $\Delta p$ and $\Delta t$ give only the **average** force. They tell you nothing about the **peak** force, which depends on the unknown shape of the F–t curve. The curve could be a triangle, a square, or a sharp spike, all with the same area. For an airbag, "the average force is cut tenfold" is what you can claim. You cannot claim the peak is exactly one tenth.
- Impulse is **signed**. Direction matters as much as size.

#### Misconception 1: "Sticking and bouncing balls receive equal impulse"

**Predict.** A 0.20 kg ball hits a wall at 6 m/s. In Trial S it sticks and stops. In Trial B it rebounds at 6 m/s. Many people say, "same incoming speed and same wall, so the same impulse."

**Refute with numbers.** Take + = toward the wall, so $p_i = 0.20 \times 6 = +1.2$ kg·m/s.

| Trial | $p_f$ | $\Delta p = J$ |
| --- | --- | --- |
| S (sticks) | $0.20 \times 0 = 0$ | $0 - 1.2 = -1.2$ N·s |
| B (bounces) | $0.20 \times (-6) = -1.2$ | $-1.2 - 1.2 = -2.4$ N·s |

> [!question] Check yourself  
> Which trial needs the larger-magnitude impulse, and what is the ratio?
>
> > [!check]- Answer & Why  
> > **Trial B, exactly 2×.** Sticking only removes the ball's momentum (1.2 → 0). Bouncing must remove it *and then* build the same amount again the other way (0 → −1.2). Both changes need the wall's push in the same direction, so they add. This is why a rubber ball knocks over a block more easily than a clay ball of equal mass and speed.

**Repair.** Always compute **final minus initial with signs**. Never judge impulse from the incoming motion alone.

#### Misconception 2: "Momentum is kinetic energy by another name"

**Predict.** Cart X: 1 kg at 4 m/s. Cart Y: 4 kg at 1 m/s. Do they share equal "amounts of motion" by both measures?

| Cart | $p = mv$ | $K = \tfrac12 mv^2$ |
| --- | --- | --- |
| X | $1 \times 4 = 4$ kg·m/s | $\tfrac12 (1)(16) = 8$ J |
| Y | $4 \times 1 = 4$ kg·m/s | $\tfrac12 (4)(1) = 2$ J |

**Refute.** The momenta are equal but the kinetic energies differ by a factor of 4, so they are different quantities.

**Repair with the structural differences:**

- $p$ is a **vector** (signed, direction matters). $K$ is a **non-negative scalar**.
- $p$ scales **linearly** with speed. $K$ scales with the **square**.
- They respond to different accumulations. Force summed over *time* gives $\Delta p$. Force summed over *distance* gives $\Delta K$, as in the work–energy theorem from the earlier unit.

---

### Contrasting Cases

All cases use the same wall or stopper and are judged by $J = p_f - p_i$.

| Case | Setup | $\Delta p$ | Lesson |
| --- | --- | --- | --- |
| **A: clay** | 0.5 kg, 4 m/s → stops | $0 - 2.0 = -2.0$ N·s | Stopping only |
| **B: rubber, same speed back** | 0.5 kg, 4 m/s → −4 m/s | $-2.0 - 2.0 = -4.0$ N·s | Reversal doubles it |
| **C: rubber, slower return** | 0.5 kg, 4 m/s → −2 m/s | $-1.0 - 2.0 = -3.0$ N·s | Between A and B |
| **D: airbag vs dashboard** | Same $\Delta p$, 10× the $\Delta t$ | Unchanged | Only the average force changes |
| **Non-example: book on table** | At rest on a table for 10 s | **0** | Weight and normal force cancel, so net force is 0 and impulse is 0 |

**What the contrast shows.** A–C differ in $\Delta p$ because they differ in how far the velocity changes. D has the same $\Delta p$ but different average force, because $\Delta t$ differs. The non-example shows that large individual forces for a long time do not give impulse: the *net* force's impulse is what counts, and when forces balance there is no change in momentum.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why an airbag lowers the average force on a passenger. Then state what an airbag's $\Delta p$ and contact time do *not* let you calculate.
>
> > [!check]- Answer & Why  
> > The passenger's momentum goes from some value to zero whether or not there is an airbag, so $\Delta p$, the impulse needed, is fixed. Since $F_{avg} = \Delta p / \Delta t$, a longer contact time means a smaller average force. What these two numbers do *not* give is the **peak** force, because many different F–t curves have the same area and the same duration.

> [!question] 2. Discrimination  
> (a) A 0.40 kg ball hits a wall at 5 m/s. It rebounds at 3 m/s. Take the incoming direction as +. Compute $\Delta p$ with its sign.  
> (b) Puck P: 2 kg at 3 m/s. Puck Q: 6 kg at 1 m/s. Compare their momenta and kinetic energies.
>
> > [!check]- Answer & Why  
> > (a) $p_i = 0.40 \times 5 = +2.0$. $p_f = 0.40 \times (-3) = -1.2$. $\Delta p = -1.2 - 2.0 = $ **−3.2 N·s**. The sign is negative because the wall's push is opposite the incoming motion, and the size exceeds 2.0 because the ball reversed.  
> > (b) $p_P = 2 \times 3 = 6$ and $p_Q = 6 \times 1 = 6$: **equal momenta**. $K_P = \tfrac12 (2)(9) = 9$ J and $K_Q = \tfrac12 (6)(1) = 3$ J: **unequal energies**. Equal $p$ does not mean equal $K$.

> [!question] 3. Novel transfer  
> A 0.15 kg baseball moves toward a bat at 40 m/s. After being hit it travels back the way it came at 50 m/s. Contact lasts 0.0007 s. Find the impulse and the average force. Does this tell you the *peak* force?
>
> > [!check]- Answer & Why  
> > Take the incoming direction as +. $p_i = 0.15 \times 40 = +6.0$. $p_f = 0.15 \times (-50) = -7.5$. $\Delta p = -7.5 - 6.0 = $ **−13.5 N·s**. $F_{avg} = -13.5/0.0007 \approx $ **−19,300 N** (backward relative to the pitch). It does **not** give the peak. The average is just area ÷ time, and the force curve could spike well above 19,300 N for a fraction of the contact.

> [!question] 4. Spiral link (kinetic energy and work–energy)  
> A constant 8 N net force pushes two carts from rest for 2 s each: cart 1 has mass 1 kg and cart 2 has mass 4 kg. (a) Compare their impulses and momenta. (b) Compare their kinetic energies. (c) If instead each cart were pushed over the *same distance*, which quantity would be equal, and why?
>
> > [!check]- Answer & Why  
> > (a) Impulse $= F\Delta t = 8 \times 2 = 16$ N·s for both, so both end with $p = 16$ kg·m/s. Speeds: 16 m/s and 4 m/s.  
> > (b) $K_1 = \tfrac12(1)(16)^2 = 128$ J and $K_2 = \tfrac12(4)(4)^2 = 32$ J: **different**.  
> > (c) **Kinetic energy** would be equal, because the work $F \times d$ is the same, and work sets $\Delta K$ (the work–energy theorem). Same force over equal *time* equalizes $\Delta p$. Same force over equal *distance* equalizes $\Delta K$.

---

### Retention Anchors

**Primitives**

- Momentum: $\vec p = m\vec v$, a signed vector in kg·m/s.
- Impulse: $J = \int F\,dt$, the area under the F–t graph, in N·s = kg·m/s.
- Impulse–momentum: $J = \Delta p = p_f - p_i$.

**Causal edges**

- Net force × time → change in momentum.
- Longer contact time, same $\Delta p$ → lower average force (the airbag principle).
- Reversal of direction → larger $|\Delta p|$ than stopping alone.

**Boundaries**

- Gives *average* force only, never the peak.
- Net force, constant mass, and a chosen sign convention are assumed.

**Refuted misconceptions**

- Sticking and bouncing receive equal impulse → refuted ($-1.2$ vs $-2.4$ N·s).
- Momentum is kinetic energy by another name → refuted (equal $p = 4$, but $K = 8$ J vs $2$ J).
