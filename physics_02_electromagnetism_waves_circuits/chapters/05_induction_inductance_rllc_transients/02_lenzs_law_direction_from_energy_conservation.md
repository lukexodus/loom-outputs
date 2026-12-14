## Lenz's Law: Direction from Energy Conservation

### Advance Organizer

**Where this fits.** Chapter 4 showed that currents make magnetic fields. The previous unit showed that a changing magnetic flux through a loop produces an EMF (energy supplied per unit charge) of size $N\,|d\Phi/dt|$. That answered *how big*. This unit answers the two questions left open: **which way does the induced current flow, and what does it cost?**

**Problem it solves.** Given any change (a magnet approaching, a field ramping down), you will name the induced current's direction. You will also be able to say where the energy goes, using only the field rules you already own plus energy conservation.

**Three one-sentence refreshers:**

- *ch04.it03:* A current loop acts like a tiny bar magnet with a north face, and a wire segment in a field feels force $I\vec L\times\vec B$.
- *ch04.it04:* Current makes a field; curl the fingers of your right hand along the current and your thumb gives the field direction at the loop's center.
- *ch05.it01:* Flux $\Phi = \vec B\cdot\vec A$ measures field through a loop, and any change in $B$, area, or angle gives EMF magnitude $N\,|d\Phi/dt|$.

**Conventions used (defaults):** Loops are viewed from above. "Induced" means produced in a conductor by changing flux, not by a battery. Numbers use magnitudes. Directions come from the procedure below. Numerical values are illustrative round numbers.

---

> [!question] Entry Prediction  
> You drop a strong, small magnet down a vertical **copper tube**. An identical-looking magnet is dropped down a **plastic tube** of the same size. Copper is non-magnetic, so the magnet does not stick to it. Compared with the plastic tube, the copper-tube magnet will:  
> (a) fall the same way, (b) fall faster, (c) fall slowly at a nearly steady speed.  
> Commit to one, and say in a sentence *why*.

> [!check]- Answer & Why  
> **(c).** Copper is a conductor, so charges can move in it. The moving magnet changes the flux through every circular slice of the tube wall, which creates EMFs and swirling currents. Those currents push back on the magnet. Plastic has almost no mobile charge, so nothing circulates and the magnet falls essentially freely. The rest of the unit turns "pushes back" into a rule and an energy account.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 (Concrete): the magnet in the tube

Hold the tube vertical and release the magnet. In plastic it drops in about a quarter of a second from 30 cm. In copper it drifts down for roughly a second or more, as if sinking through honey. It reaches a steady speed almost immediately. Touch the magnet to the tube and nothing sticks, so the force is not attraction to copper. It exists *only while the magnet moves*.

Now shrink the problem. A copper tube is a stack of thin horizontal copper rings. If we understand **one ring** with a magnet approaching from above, we understand the tube.

#### Stage 2 (Representational): one ring, one approaching magnet

Here is the setup, side view, with the magnet's north pole pointing down.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 290" width="440" role="img" aria-label="Magnet approaching a copper ring (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Magnet N-pole-down approaching a copper ring: external and induced field directions (svg_diagram)</title>  
<rect x="150" y="15" width="70" height="35" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="185" y="38" text-anchor="middle">S</text>  
<rect x="150" y="50" width="70" height="35" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="185" y="73" text-anchor="middle">N</text>  
<line x1="250" y1="25" x2="250" y2="75" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="260" y="55">v (moving down)</text>  
<ellipse cx="185" cy="215" rx="85" ry="20" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="278" y="219">copper ring</text>  
<line x1="185" y1="92" x2="185" y2="192" stroke="currentColor" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#ah)" />  
<text x="195" y="140">B_ext points down (growing)</text>  
<line x1="225" y1="228" x2="225" y2="190" stroke="currentColor" stroke-width="2.5" marker-end="url(#ah)" />  
<text x="232" y="183">B_ind points up</text>  
<line x1="150" y1="246" x2="215" y2="246" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="185" y="270" text-anchor="middle">I: counterclockwise seen from above</text>  
</svg>

---

### Worked Example 1: Direction of the induced current

Work through five steps. Each step says *what* and *why*.

| Step | Action | Result for this ring |
| --- | --- | --- |
| 1 | Pick the loop and find the external field's direction through it. *Why: the rule compares against what is already there.* | Field lines leave a north pole, so through the ring $\vec B_{ext}$ points **down**. |
| 2 | Decide whether the flux is changing, and how. *Why: no change means no EMF and nothing to oppose.* | The magnet is approaching, so $B$ at the ring grows. Downward flux **increases**. |
| 3 | Find the arrow of the change: $\Delta\vec B = \vec B_{after}-\vec B_{before}$. The induced field points **opposite** to it. | Growth is "more downward," so $\Delta\vec B$ is down and the induced field $\vec B_{ind}$ points **up**. |
| 4 | Right-hand rule: thumb along $\vec B_{ind}$ inside the loop, fingers curl along the current. | Thumb up gives **counterclockwise** seen from above. |
| 5 | Check by force: the loop is a tiny magnet. | Counterclockwise seen from above makes the ring's top face a **north** face. North facing north repels, so the ring pushes the magnet **up**, against its fall. ✓ |

Step 3 is the new idea, called **opposition to the change in flux**. The next sections justify it with energy. Step 5 is your self-check, because a wrong direction shows up as a force that helps the motion.

**The minus sign.** Faraday's law is often written $\mathcal E = -N\,d\Phi/dt$. The size is what you already know. The minus sign is this opposition rule in symbols.

---

### Worked Example 2: Size of the current and where the power goes

Over a 0.010 s interval, the flux through the ring grows by $\Delta\Phi = 2.0\times10^{-4}$ Wb. The ring has $N=1$ turn and resistance $R = 4.0\ \text{m}\Omega$.

1. **EMF (size).** $\mathcal E = \Delta\Phi/\Delta t = (2.0\times10^{-4})/(1.0\times10^{-2}) = 2.0\times10^{-2}$ V.
2. **Current.** The ring is a closed conductor, so Ohm's law applies: $I = \mathcal E/R = (2.0\times10^{-2})/(4.0\times10^{-3}) = 5.0$ A.
3. **Heat power in the ring.** $P = I^2R = 25\times 4.0\times10^{-3} = 0.10$ W.
4. **Cross-check with source power.** The EMF delivers $\mathcal E I = 0.020\times5.0 = 0.10$ W. ✓ The same power balance you used in DC circuits holds here.
5. **Where does 0.10 W come from?** The magnet is being pushed against the repulsion. If it moves at $v = 0.50$ m/s, the opposing force must be $F = P/v = 0.10/0.50 = 0.20$ N. That is almost exactly the weight of a 20 g magnet ($0.020\times9.8 = 0.196$ N). So a 20 g magnet is balanced, and crawls at steady speed, when the braking force equals its weight.

---

### Faded Example 1: S pole first

The same ring, but the magnet is flipped so its **south** pole points down, still approaching from above.

Steps 1 and 2 are done for you. Field lines *enter* a south pole, so through the ring $\vec B_{ext}$ points **up**, and it is **growing** as the magnet nears.

> [!question] Faded Step (Steps 3–5)  
> Complete steps 3–5: the induced field direction, the current sense seen from above, and the force check.

> [!check]- Answer & Why  
> **Step 3:** The change is "more upward," so $\vec B_{ind}$ points **down**.  
> **Step 4:** Thumb down gives **clockwise** seen from above.  
> **Step 5:** Clockwise from above makes the ring's top face a **south** face. South facing the magnet's south pole repels, so the force is upward and opposes the fall ✓.  
> *Why it matters:* flipping the magnet flips the current but not the outcome. The brake works for either pole because the rule opposes the change, whatever the starting direction.

### Faded Example 2: A field that just switches off

A flat circular loop lies on a table in a uniform field pointing **up** through it. The field is ramped down to zero over 0.25 s. Nothing moves; only $B$ changes. Step 1 is done: $\vec B_{ext}$ is up.

> [!question] Faded Steps (2–5)  
> (a) Is the upward flux increasing or decreasing, and what is the arrow of the change? (b) What is the induced field direction, and the current sense seen from above? (c) If $B$ goes from 0.50 T to 0 and the loop radius is 5.0 cm, what is the EMF magnitude?

> [!check]- Answer & Why  
> (a) Upward flux is **decreasing**, so $\Delta\vec B = 0 - (\text{up})$ points **down**.  
> (b) The induced field is opposite to $\Delta\vec B$, so it points **up**, the same as the original field. Thumb up gives **counterclockwise** seen from above.  
> (c) $A=\pi r^2 = \pi(0.050)^2 = 7.85\times10^{-3}$ m². $\Delta\Phi = 0.50\times7.85\times10^{-3} = 3.93\times10^{-3}$ Wb. $\mathcal E = 3.93\times10^{-3}/0.25 = 1.6\times10^{-2}$ V.  
> *Why it matters:* the loop is at rest and nothing is "falling," yet the rule still works. Opposition is about the change in flux, not about motion.

---

### First-Principles Mechanism & Misconceptions

#### Why must the induced effect oppose the change?

Mechanisms come from energy. Suppose the opposite: the induced current's force **helps** the magnet's motion.

- **Opposing case.** The drag is $F=kv$, where $k$ is a constant set by the tube. Newton's second law gives $m\,dv/dt = mg - kv$. This is "rate proportional to the remaining gap" with a gap that closes. The speed rises to a **terminal speed** (the steady speed where forces balance) $v_t = mg/k$, with time constant $\tau = m/k$.
- **Helping case.** $m\,dv/dt = mg + kv$. The growth rate is proportional to $v$ itself, so $v\propto e^{kt/m}$ grows **without bound**. A faster magnet changes the flux faster, giving larger EMF and larger current, which gives a larger helping force.

The helping case gives unlimited kinetic energy from a tabletop magnet and a copper ring, while the current also heats the ring. By the work-energy theorem, kinetic energy rising with no energy input breaks conservation of energy. So the force **must** oppose the motion. Of the two signs, the opposing one is the only one where energy is conserved, which is what Lenz's law states.

```mermaid
flowchart TD
A["Magnet moves, so B through the metal changes"] --> B["Flux changes: EMF = N times |dΦ/dt|"]
B --> C{"Closed conducting path?"}
C -- "No (cut or open)" --> D["EMF exists, but no sustained current, no braking"]
C -- "Yes (ring, tube wall)" --> E["Current I = EMF / R"]
E --> F["Current's own field opposes the CHANGE in flux"]
F --> G["Force on magnet opposes its motion, grows with speed"]
G --> H["Work done against that force becomes heat I²R in the metal"]
```

#### Eddy-current braking

**Eddy currents** are closed loops of current that swirl inside a bulk conductor (a tube wall, a metal plate) when the flux through it changes. **Eddy-current braking** is the drag they cause on whatever moves relative to them. Its three signatures follow from the chain above:

- The drag grows with speed ($\mathcal E\propto v$, $I\propto\mathcal E$, $F\propto I$), so $F\propto v$ and the power is $P=Fv\propto v^2$.
- Braking needs **no contact** and **no friction**.
- At rest, there is no braking at all.

---

### Worked Example 3: Tube energy budget

A 20 g magnet falls 0.30 m through the copper tube and moves at a steady 0.50 m/s for essentially the whole drop. Where does its energy go?

1. **Gravitational energy lost:** $mgh = 0.020\times9.8\times0.30 = 0.059$ J.
2. **Kinetic energy gained:** $\tfrac12mv^2 = \tfrac12(0.020)(0.50)^2 = 0.0025$ J.
3. **Energy balance:** $0.059 - 0.0025 \approx 0.056$ J went into $I^2R$ heating of the copper. Heat is therefore about **96%** of the lost gravitational energy.
4. **Power check:** $P=mgv = 0.196\times0.50 = 0.098\approx0.10$ W, matching Worked Example 2.

The heat is small but real. Spread over, say, 0.10 kg of copper ($c = 385$ J/kg·K), the temperature rises by $0.056/(0.10\times385)\approx1.5\times10^{-3}$ K. That is far too small to feel, but the energy is accounted for.

---

#### Misconception 1: "The induced field always opposes the external field"

> [!question] Predict  
> The magnet from Worked Example 1 passes through the ring and keeps falling, so it is now **below** the ring, moving away. The ring still sits in the magnet's field, which still points **down** through it, but the field is **getting weaker**. What is the induced current's sense seen from above: counterclockwise as before, clockwise, or zero? Does the ring pull or push the magnet?

> [!check]- Refute & Repair  
> **Refute.** The downward flux is now **decreasing**, so the arrow of the change is **up**. The induced field is opposite to *that*, so it points **down**, the **same** direction as the external field. Thumb down gives **clockwise** seen from above. The ring's bottom face is a north face and the magnet's top is a south face, so they **attract**, pulling the magnet back up. The current is reversed from the approach, and it still opposes the motion.  
> **Repair.** The induced field opposes the **change** in flux, not the field itself. When flux grows, the induced field points against the external field. When flux shrinks, it points along it. Always compute the arrow of the change first.

#### Misconception 2: "Energy removed by magnetic braking simply vanishes"

> [!question] Predict  
> At terminal speed, the magnet's kinetic energy is constant, yet it keeps losing gravitational potential energy. If the tube is a mere passive piece of metal, where did that energy go? Say what instrument would detect it.

> [!check]- Refute & Repair  
> **Refute.** The energy appears as **heat**, $I^2R$ in the copper, as Worked Example 3 showed (about 0.056 J for a 30 cm drop). A sensitive thermometer on the tube would read a rise of about a millikelvin. Nothing vanishes. If the energy truly vanished, the energy-conservation argument that *forces* the opposition would collapse.  
> **Repair.** Magnetic braking converts mechanical energy into thermal energy through the induced currents, exactly like a resistor.

#### Boundary conditions: when the model applies and when it breaks

- **It needs a closed conducting path.** Without a closed loop, charge conservation forbids sustained current. An open loop still has an EMF across the gap, but no sustained current means no $I^2R$ and no braking.
- **It needs a changing flux.** A uniform, constant field gives no EMF, so no brake.
- **Opposition weakens the change; it does not erase it.** If it fully cancelled the change, the EMF causing it would vanish, which is self-contradictory. The Exit Check puts numbers on how small the induced field is.
- **Better conductors brake harder** (lower $R$ gives larger $I$); non-conductors barely brake.

---

### Contrasting Cases

| Case | Closed conducting path? | Flux changing? | EMF | Sustained current | Force on magnet | Energy end state |
| --- | --- | --- | --- | --- | --- | --- |
| **1. Copper tube, magnet falling** | Yes (rings around the wall) | Yes | Yes | Yes, swirling around the axis | Opposes motion, $\propto v$ | Heat in tube |
| **2. Single closed ring, magnet approaching** | Yes | Yes (growing) | Yes | Yes, counterclockwise seen from above (N end down) | Repulsion, up | Heat in ring |
| **3. Same ring, magnet leaving** | Yes | Yes (shrinking) | Yes | Yes, **reversed** (clockwise) | Attraction, up | Heat in ring |
| **Non-example A: cut ring (open loop)** | **No** (gap) | Yes | Yes (appears across the gap) | **No** (only a brief pile-up of charge at the gap) | **None**, free fall | No heating |
| **Non-example B: magnet at rest inside the copper tube** | Yes | **No** | **No** | **No** | **None** | No heating |

**What to notice:** Cases 2 and 3 are the same ring with opposite flux trends, and the current reverses. Non-example A has an EMF but no braking. Non-example B has the conductor but no braking. Both ingredients, a changing flux **and** a closed conducting path, must be present together.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism Recall  
> Starting from "the magnet moves," write the chain of causes that ends with the magnet slowing, and say where the lost energy ends up. Then state which link is missing for a ring with a gap cut in it.

> [!check]- Answer & Why  
> Magnet moves → flux through the conductor changes → EMF ($N|d\Phi/dt|$) → closed path gives current $I=\mathcal E/R$ → that current's field opposes the *change* → force on the magnet opposes its motion → work done against it becomes $I^2R$ heat in the metal. The cut ring has an EMF but is missing the "closed path gives sustained current" link, so there is no force and no heat.  
> *Why:* each link feeds the next. Energy conservation is what fixes the sign of the force link.

> [!question] 2. Discrimination  
> Which of these produces a strong braking force on a falling magnet, and which do not? Give one reason each.  
> (i) Intact copper tube, magnet falling.  
> (ii) Copper tube with a lengthwise cut along its entire length.  
> (iii) Magnet held motionless inside an intact copper tube.  
> (iv) Plastic tube of the same size.

> [!check]- Answer & Why  
> (i) **Strong:** closed circular paths and a changing flux are both present.  
> (ii) **Much weaker:** the cut breaks the big circular paths around the axis. Some smaller loops can still form in the wall, so it is weaker rather than necessarily zero.  
> (iii) **None:** no flux change means no EMF.  
> (iv) **Essentially none:** the plastic has almost no mobile charge to carry current.  
> *Why:* braking needs both a changing flux and a closed conducting path with mobile charge.

> [!question] 3. Novel Transfer: a copper plate entering a field region  
> Look down at a table. A square copper plate slides to the **right** and enters a region where a uniform field points **down into the table**. There is no field outside the region.  
> (a) While the plate is entering, is the downward flux through the plate increasing or decreasing? Give the sense of the induced current seen from above.  
> (b) Use $I\vec L\times\vec B$ on the part of the current inside the field to confirm the force direction.  
> (c) What happens once the plate is entirely inside the uniform region?

> [!check]- Answer & Why  
> (a) The flux **increases**, so $\Delta\vec B$ is down and the induced field points **up** (out of the table). That is **counterclockwise** seen from above.  
> (b) On the current segment inside the field, counterclockwise gives current toward the top of your view. With $\vec B$ down into the table, up-current × down-field $= -\hat x$, the **left** direction. That opposes the rightward motion ✓.  
> (c) Inside a uniform field, the flux no longer changes, so there is no EMF and **no braking**; the plate coasts. The brake returns when the plate *leaves* the region, since the flux then decreases and the induced current reverses.  
> *Why:* only the *changing* part of the process produces force. The plate moves the whole time, but only a changing flux produces eddy currents.

> [!question] 4. Spiral Link: Biot–Savart (ch04.it04) and "oppose" versus "cancel"  
> Use the ring from Worked Example 2 ($I = 5.0$ A), now with radius 2.0 cm. The field at a loop's center is $B=\mu_0I/(2R)$ with $\mu_0=4\pi\times10^{-7}$ T·m/A. (a) Compute the induced field at the center. (b) Compare it with the *change* in the magnet's field across the ring, using $\Delta\Phi = 2.0\times10^{-4}$ Wb over the ring's area. What does the comparison say about "opposes" versus "cancels"?

> [!check]- Answer & Why  
> (a) $B_{ind} = (4\pi\times10^{-7})(5.0)/(2\times0.020) = 1.6\times10^{-4}$ T.  
> (b) $A=\pi r^2=\pi(0.020)^2=1.26\times10^{-3}$ m², so $\Delta B_{avg}=\Delta\Phi/A = 2.0\times10^{-4}/1.26\times10^{-3}\approx0.16$ T. The induced field is only about **0.1%** of the change it opposes.  
> *Why:* the ring resists the change but cannot erase it. If it did, the net flux would stop changing, the EMF would vanish, and the current would stop. Opposition is a slight pushback, and that pushback is exactly what drains the magnet's energy into heat.

> [!question] 5. Spiral Link: Work and Energy Conservation (ch00.it12)  
> A 20 g magnet falls 0.30 m down the copper tube and ends at 0.50 m/s. (a) What fraction of the lost gravitational energy becomes heat? (b) If the same magnet fell 0.30 m in plastic with no braking, what would its final speed be?

> [!check]- Answer & Why  
> (a) Lost gravitational energy $=mgh=0.059$ J; kinetic energy gained $=0.0025$ J; heat $\approx0.056$ J, so about **96%**.  
> (b) With no braking, all of it becomes kinetic energy: $\tfrac12mv^2=mgh$, so $v=\sqrt{2gh}=\sqrt{2\times9.8\times0.30}=2.4$ m/s. The brake cuts the final speed about five-fold.  
> *Why:* the work-energy theorem holds with or without a brake. The brake simply chooses a different destination for the energy: heat instead of motion.

---

### Retention Anchors

**Lean primitives**

- Induced current direction: **find the arrow of the change in $B$ through the loop, then make an induced field opposite to it** (thumb along $\vec B_{ind}$, fingers give the current).
- Sustained induced current needs a **closed conducting path** and a **changing flux** together.
- Eddy-current braking: $F\propto v$, so terminal speed $v_t=mg/k$, and power $P=Fv\propto v^2$.

**Causal edges**

- Magnet moves → flux changes → EMF → (closed path) current → field opposes the change → force opposes motion → heat $I^2R$.
- If the force helped instead, $v\propto e^{kt/m}$ gives unlimited energy with no source, so energy conservation forces opposition.
- Opposition weakens the flux change but cannot cancel it; the induced field is a tiny fraction of the change.

**Refuted misconceptions**

- ✗ "Induced field always opposes the external field." ✓ It opposes the *change* in flux; when flux shrinks, the induced field points *along* the external field.
- ✗ "Braking energy vanishes." ✓ It becomes $I^2R$ heat in the conductor; mechanical energy is conserved as thermal energy.

**Boundary:** An open loop has an EMF but no sustained current, so there is no braking and the magnet falls freely. A magnet at rest or in a uniform field feels no brake either.
