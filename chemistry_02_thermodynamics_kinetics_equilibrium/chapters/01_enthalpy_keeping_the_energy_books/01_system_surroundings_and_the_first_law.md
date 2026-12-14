## System, Surroundings, and the First Law

### Advance Organizer

**Where this fits.** This course predicts whether a reaction will happen, how fast, and where it settles. Chapter 1 builds the energy books for chemistry. Before you can ask whether a reaction releases or absorbs energy, you need a bookkeeping rule that says where energy is, which direction it moved, and in what form. This unit builds that rule: draw a boundary, label every energy crossing it, and add them up. The next unit (ch01.it02) measures one of those crossings with a calorimeter.

**Two refreshers.**

- *Heat and temperature (ch00.it04):* temperature tracks the average kinetic energy of particles, while heat is energy moving from hotter to colder because particles collide.
- *Gases and pressure (ch00.it05):* gas pressure is particle collisions with a wall, and $PV = nRT$ links pressure, volume, moles, and Kelvin temperature.

**New terms (pre-trained here).**

- **Internal energy, $U$:** the total kinetic plus potential energy of all particles in the thing you are studying.
- **Work:** energy transferred when a force pushes something through a distance. In this unit, that "something" is a moving wall.

> [!question] Entry Prediction  
> You click a hand-warmer pouch and it warms your hand. A student says: "The reaction *made* energy." Using only energy conservation (energy is never created or destroyed), where must the energy that warmed your hand have been *before* you clicked?
>
> (a) Nowhere. It was created. (b) Stored in the particles of the pouch's contents. (c) Stored in your hand.

> [!check]- Answer & Why  
> **(b).** Conservation of energy forbids creation. The pouch's chemicals held potential energy in how their particles were arranged and attracted to each other. After the reaction, the products hold less of it, and the difference left as heat. The rest of this unit makes that bookkeeping precise.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a syringe of trapped air)

Plug the tip of a syringe so the air inside cannot escape. Three things can happen:

1. You push the plunger in. Your hand does work on the air, and the air warms up.
2. You hold the syringe in a warm hand. Heat flows in, and the plunger drifts outward.
3. You release the plunger. The air pushes it out against room air and cools slightly.

In each case the energy of the trapped air changes because energy crossed the syringe's boundary, either as heat or as work.

#### Stage 2: Representational (draw the boundary)

The **system** is the part of the universe you choose to track. The **surroundings** are everything else. The **boundary** is the imaginary line between them. Here we assume matter does not cross it, so only energy does.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 235" role="img" aria-labelledby="pistontitle" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px">  
<title id="pistontitle">(svg_diagram) Piston: system boundary, heat q entering, and expansion work against external pressure</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<line x1="60" y1="70" x2="310" y2="70" />  
<line x1="60" y1="170" x2="310" y2="170" />  
<line x1="60" y1="70" x2="60" y2="170" />  
<rect x="234" y="72" width="10" height="96" fill="currentColor" fill-opacity="0.25" />  
<line x1="244" y1="120" x2="310" y2="120" />  
</g>  
<rect x="174" y="72" width="10" height="96" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<rect x="55" y="64" width="184" height="112" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="95" y="125">SYSTEM (gas)</text>  
<text x="60" y="30">SURROUNDINGS (everything outside the dashed line)</text>  
<line x1="186" y1="52" x2="230" y2="52" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="60" y="48" font-size="11">piston moves out: ΔV &gt; 0</text>  
<line x1="120" y1="215" x2="120" y2="180" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="130" y="212">q &gt; 0: heat in</text>  
<g stroke="currentColor" stroke-width="2">  
<line x1="360" y1="90" x2="250" y2="90" marker-end="url(#ah)" />  
<line x1="360" y1="150" x2="250" y2="150" marker-end="url(#ah)" />  
</g>  
<text x="362" y="120">P_ext</text>  
<text x="300" y="195">w = −P_ext·ΔV (negative here)</text>  
</svg>

The dashed ghost piston marks where the piston started. The solid one marks where it ended. Heat crosses the bottom boundary, and work crosses the moving piston.

```mermaid
flowchart LR
  S["SURROUNDINGS"]
  Y["SYSTEM: internal energy U"]
  S -- "q > 0: heat IN" --> Y
  Y -- "q < 0: heat OUT" --> S
  S -- "w > 0: work done ON system" --> Y
  Y -- "w < 0: work done BY system" --> S
```

#### Stage 3: Abstract (the invariant rules)

**Sign convention.** Every sign is written from the *system's* point of view, like a bank account where deposits are positive.

| Quantity | Positive (+) | Negative (−) |
| --- | --- | --- |
| $q$ (heat) | energy enters the system | energy leaves the system |
| $w$ (work) | surroundings do work *on* the system (compression) | system does work *on* the surroundings (expansion) |
| $\Delta U = U_{final} - U_{initial}$ | system's internal energy rises | system's internal energy falls |

**First law:**

$$
\Delta U = q + w
$$

**Expansion work** against a constant external pressure $P_{ext}$:

$$
w = -P_{ext}\,\Delta V
$$

*Why the minus sign:* the piston has area $A$. The gas pushes with force $P_{ext}A$ over a distance $d$, so work done *by* the gas is $P_{ext}Ad = P_{ext}\Delta V$. Work *on* the system is the negative of that. Pa × m³ = N·m = J. For liters and atmospheres, use $1\ \text{L·atm} = 101.325\ \text{J}$, since 1 atm = 101,325 Pa and 1 L = $10^{-3}$ m³.

#### Worked Example 1 (complete)

A gas in a piston absorbs **500 J** of heat and expands from **2.00 L to 5.00 L** against a constant **1.00 atm** external pressure. Find $w$ and $\Delta U$.

1. **Signs first.** Heat enters, so $q = +500$ J. The gas expands ($\Delta V > 0$), so it does work on the surroundings and $w$ must be negative.
2. **Volume change.** $\Delta V = 5.00 - 2.00 = +3.00$ L.
3. **Work.** $w = -(1.00\ \text{atm})(3.00\ \text{L}) = -3.00\ \text{L·atm}$. Converting, $-3.00 \times 101.325 = -304$ J. The sign matches step 1.
4. **First law.** $\Delta U = q + w = +500 + (-304) = +196$ J.

*Why this makes sense:* 500 J came in, but 304 J left as work pushing the piston. Only the remainder, 196 J, stayed inside as higher internal energy.

#### Faded Example 1 (you finish it)

A gas is compressed from **4.00 L to 1.50 L** by a constant **2.00 atm** external pressure. During this it loses **200 J** as heat. Step 1: $\Delta V = 1.50 - 4.00 = -2.50$ L.

> [!question] Faded Step 2  
> Compute $w$ in L·atm and in J. Before calculating, predict its sign.

> [!check]- Answer & Why  
> Compression means work is done *on* the gas, so $w > 0$. $w = -(2.00)(-2.50) = +5.00$ L·atm $= +507$ J. The minus sign in the formula and the negative $\Delta V$ cancel to give a positive result.

> [!question] Faded Step 3  
> Find $\Delta U$, with $q = -200$ J.

> [!check]- Answer & Why  
> $\Delta U = q + w = -200 + 507 = +307$ J. The surroundings put in 507 J of work and the gas gave back only 200 J as heat, so the net result is a gain in internal energy. Compression usually warms a gas for this reason.

#### Faded Example 2 (less support)

> [!question] Faded Example 2  
> A reaction inside a cylinder with a movable piston produces gas. The volume rises by **0.500 L** against a constant **1.00 atm**, and the system releases **40 J** as heat. Find $q$, $w$, and $\Delta U$ in joules.

> [!check]- Answer & Why  
> Heat is released, so $q = -40$ J. The gas expands, so $w = -(1.00)(0.500) = -0.500$ L·atm $= -50.7$ J. $\Delta U = -40 + (-50.7) = -90.7$ J. Both crossings carry energy *out*, so the system's internal energy falls by more than either one alone.

### First-Principles Mechanism & Misconceptions

#### Why expansion lowers a gas's energy

Gas particles bounce off the piston. A piston moving *away* is a receding wall, so particles rebound slower than they arrived, like a ball hitting a backing-away paddle. The gas loses kinetic energy and the piston gains it. That energy transfer is $w < 0$. When the piston moves *in*, particles rebound faster and the gas gains kinetic energy, which is $w > 0$. Heat works differently. It is energy handed across the boundary through random collisions between particles on either side, without any wall needing to move.

#### Misconception 1: "Exothermic reactions create energy"

**Predict.** A pouch releases 2,000 J as heat. A student claims the reaction made 2,000 J. What does energy conservation say about this claim?

> [!question] Predict  
> If the pouch's contents *created* 2,000 J, what would the total energy of pouch plus hand do? Is that allowed?

> [!check]- Answer & Why  
> The total would rise by 2,000 J, which conservation of energy forbids. The 2,000 J must have been in the system beforehand.

**Refute.** "Exothermic" means only that energy flows *out of the system as heat*. The energy that left was potential energy stored in how the reactants' particles were arranged and attracted. The products hold less of it. For the pouch, $\Delta U \approx -2000$ J for the contents, and the hand and air gain 2,000 J. Nothing was created, only moved.

**Repair.** Say "energy was *transferred* from stored form to thermal form," never "energy was made."

#### Misconception 2: "Positive $q$ means the system gave off heat"

**Predict.** A cold pack feels cold because it takes heat from your skin. What is the sign of $q$ for the pack's contents?

> [!question] Predict  
> Is $q$ positive or negative for the *pack's contents* as the system?

> [!check]- Answer & Why  
> **Positive.** Energy enters the pack's contents, so the ledger records a deposit, $q > 0$. Your skin feels cold because it is *losing* energy, not because the pack has a negative $q$.

**Refute.** "Positive" is a bookkeeping word meaning *added to the system's account*, not "hot" or "released." A cold pack is warmed from your hand and has $q>0$. Temperature (average particle kinetic energy) and $q$ (energy in transit) are different quantities.

**Repair.** Before assigning any sign, name the system and ask: *did energy enter or leave it?*

#### Boundary conditions (when the model applies and when it breaks)

- **$w=-P_{ext}\Delta V$ covers only expansion or compression against a constant external pressure.** Stirring a flask or running an electric current through it also does work, with $\Delta V = 0$, so this formula would wrongly give zero.
- **Expansion into a vacuum has $P_{ext}=0$,** so $w=0$ even though $\Delta V>0$. Nothing pushes back, so no work is done.
- **A rigid sealed flask has $\Delta V = 0$,** so $w=0$ and $\Delta U = q$.
- **The convention here is "work *on* the system is positive."** Some older physics texts flip $w$ to "work *by* the system," which changes the first law's sign. Always check the convention.
- **The first law is a ledger, not a forecast.** A mixture of hydrogen and oxygen can sit unchanged for years at room temperature even though the ledger would show a large negative $\Delta U$ if it reacted. Whether a reaction is favored overall (*thermodynamic* control) and whether it happens quickly (*kinetic* control) are separate questions, built later in this course. The first law answers neither.

### Contrasting Cases

| Case | System | Heat $q$ | Work $w$ | $\Delta U$ | What it teaches |
| --- | --- | --- | --- | --- | --- |
| A. Gas heated, expands | gas in piston | + | − | depends on sizes | both channels, opposite signs |
| B. Reaction in rigid sealed flask, heat goes to bath | flask contents | − | 0 | − | $\Delta V=0$, so $\Delta U=q$ |
| C. Gas compressed, heat escapes | gas in piston | − | + | depends on sizes | signs reversed from A |
| D. Gas expands into vacuum | gas | $\Delta U = q$ here | 0 ($P_{ext}=0$) | equals $q$ | volume rose but no work |
| **Non-example:** stirring an insulated flask | liquid | 0 | + (paddle does work) | + | $\Delta V = 0$, yet $w \neq 0$, so $-P\Delta V$ does **not** apply |

Compare A and C: the same formula gives opposite signs because $\Delta V$ flips. Compare D and the non-example: one has $\Delta V \neq 0$ with $w = 0$, the other has $\Delta V = 0$ with $w \neq 0$. Volume change alone does not decide the work. What matters is the *kind* of work and the pressure pushing back.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain (a) why $w$ is negative when a gas expands and (b) why the formula has a minus sign in $w=-P_{ext}\Delta V$.

> [!check]- Answer & Why  
> (a) Particles hitting a receding piston rebound slower, so the gas loses kinetic energy to the piston, and energy leaving through work is negative. (b) $P_{ext}\Delta V$ is the work done *by* the gas. The convention counts work *on* the system, so the sign flips.

> [!question] 2. Discrimination  
> Assign signs ($+$, $-$, or $0$) for $q$, $w$, and $\Delta U$ (when determinable), taking the reacting contents as the system. (i) An exothermic reaction in a rigid sealed flask whose water bath warms up. (ii) A gas compressed by a piston while it loses less heat than the work put in. (iii) A cold pack whose contents absorb heat from a hand.

> [!check]- Answer & Why  
> (i) $q<0$, $w=0$ (rigid, $\Delta V=0$), $\Delta U<0$. (ii) $w>0$, $q<0$, and since work in exceeds heat out, $\Delta U>0$. (iii) $q>0$ (energy enters the contents), $w \approx 0$ (no volume change is described), so $\Delta U>0$. The rule in each case is to name the system and ask which way energy crossed.

> [!question] 3. Novel transfer  
> A gas expands from **1.00 L to 3.50 L** against a constant **0.800 atm**, and its internal energy *falls* by **50.0 J**. Find $q$. Does the gas absorb or release heat?

> [!check]- Answer & Why  
> $w = -(0.800)(2.50) = -2.00$ L·atm $= -203$ J. Rearranging $\Delta U = q + w$ gives $q = \Delta U - w = -50.0 - (-203) = +153$ J. The gas *absorbs* heat, yet $\Delta U$ is still negative, because the 203 J of work out is larger than the 153 J of heat in.

> [!question] 4. Spiral link (gas law and pressure, ch00.it05)  
> Zinc reacts with acid in a cylinder with a movable piston and produces **0.0100 mol of H₂ gas** at **298 K** under a constant **1.00 atm**. Ignore the volume of liquid and solid. Use $R = 0.08206\ \text{L·atm/(mol·K)}$ to find the volume the gas occupies, then $w$ in joules.

> [!check]- Answer & Why  
> $V = nRT/P = (0.0100)(0.08206)(298)/(1.00) = 0.245$ L. The gas pushes the piston out, so $\Delta V = +0.245$ L and $w = -(1.00)(0.245) = -0.245$ L·atm $= -24.8$ J. This is a real chemical effect: a reaction that makes gas does expansion work on its surroundings. The gas law supplied $\Delta V$, and the first-law rule supplied the sign.

### Retention Anchors

**Lean primitives**

- System = what you track. Surroundings = the rest. Boundary = the line between them.
- $U$ is the total kinetic plus potential energy of the system's particles.
- Heat is energy crossing the boundary by particle collisions. Work is energy crossing it by a moving wall.
- Every sign is written from the *system's* viewpoint, with positive meaning energy in.
- $\Delta U = q + w$, and $w = -P_{ext}\Delta V$ for constant-pressure expansion or compression. $1\ \text{L·atm} = 101.325\ \text{J}$.

**Causal edges**

- Receding piston → particles rebound slower → gas loses kinetic energy → $w<0$.
- Rigid container → $\Delta V=0$ → $w=0$ → $\Delta U=q$.
- Reaction releases heat → stored particle-arrangement potential energy decreased → energy *moved* to the surroundings, not created.
- Volume change alone does not set the work. The pushing-back pressure does (vacuum gives $w=0$).

**Refuted misconceptions**

- "Exothermic reactions create energy." No. They transfer stored energy out as heat, and the system's $U$ drops.
- "Positive $q$ means the system gave off heat." No. Positive $q$ means energy *entered* the system.
