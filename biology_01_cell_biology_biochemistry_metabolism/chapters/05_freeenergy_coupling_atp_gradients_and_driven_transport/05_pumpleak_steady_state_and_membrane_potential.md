## Pump–Leak Steady State and Membrane Potential

### Advance Organizer

You know from the last unit (primary active transport) that the Na⁺/K⁺ pump spends one ATP to push 3 Na⁺ out and pull 2 K⁺ in. This unit puts that pump into a whole cell whose membrane also **leaks**. A leak is passive movement of an ion through open channels, in the direction its driving force pushes it.

It answers three questions:

1. Why does a resting cell keep spending ATP when nothing seems to change?
2. What sets the voltage across its membrane?
3. If you disturb the system, what changes first, what changes later, and in which direction?

Two refreshers:

- **Steady state:** a level stays constant because inflow equals outflow, like a leaky bucket under a tap.
- **Osmosis:** water moves toward the side with more dissolved particles. Only particles that cannot cross the membrane cause lasting swelling or shrinking.

Three terms used throughout:

- **Membrane voltage, $V$:** the inside's electrical potential measured relative to the outside. A value of $-85$ mV means the inside is negative.
- **Depolarize:** $V$ moves up from its resting value, toward zero or beyond. **Hyperpolarize:** $V$ becomes more negative.
- **Nernst potential, $E$:** the voltage at which one particular ion has zero net flux.

> [!question] Entry Prediction  
> A resting cell has $V=-85$ mV. You add **ouabain**, a plant toxin that binds the Na⁺/K⁺ pump and stops its cycle. **One second later**, what is $V$?  
> (a) 0 mV (b) a few mV less negative (c) more negative (d) about $+67$ mV
>
> Commit to an answer and a one-line reason.

> [!check]- Answer & Why  
> **(b).** Stopping the pump removes only its small direct contribution to the voltage. The Na⁺ and K⁺ concentration differences are still almost fully present one second later, and they produce most of the voltage. The rest of this unit shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one model cell

This is an animal cell at 37 °C with typical, rounded concentrations.

| Ion | Inside (mM) | Outside (mM) | Nernst potential |
| --- | --- | --- | --- |
| K⁺ | 140 | 4 | $E_K=-95$ mV |
| Na⁺ | 12 | 145 | $E_{Na}=+67$ mV |

For a $+1$ ion at this temperature, $E \approx 61.5\,\log_{10}([\text{out}]/[\text{in}])$ mV.

Its membrane has many more open K⁺ channels than Na⁺ channels. We describe this with a **conductance** $g$, meaning how readily an ion carries charge across the membrane. Here $g_K : g_{Na} = 10 : 1$.

Its measured resting voltage is $-85$ mV.

#### Worked Example 1: is anything at equilibrium?

**Step 1. Find each driving force, $V-E$.** This tells us which way each ion leaks.

- K⁺: $-85-(-95)=+10$ mV. A positive value pushes a positive ion **out**.
- Na⁺: $-85-67=-152$ mV. A negative value pushes a positive ion **in**.

Neither value is zero, so **neither ion is at equilibrium**.

**Step 2. Estimate the relative leak sizes** as conductance × driving force. Ease of crossing and strength of push both matter.

- K⁺ leak: $10\times10=100$ units outward.
- Na⁺ leak: $1\times152\approx150$ units inward.

**Step 3. Compare with the pump.** To hold concentrations constant, the pump must return 150 units of Na⁺ outward and 100 units of K⁺ inward. That ratio is exactly $3:2$, which matches the pump's stoichiometry.

| Ion | Leak | Pump | Net change inside |
| --- | --- | --- | --- |
| Na⁺ | 150 in | 150 out | 0 |
| K⁺ | 100 out | 100 in | 0 |

**Conclusion:** concentrations are constant while ions stream both ways. This is a **steady state**, and ATP pays for it. At **equilibrium**, each net flux would be zero without any pump.

#### Representation: where the voltage sits

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 175" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Membrane voltage between Nernst potentials (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="175" fill="`#ffffff`" />  
<text x="320" y="18" text-anchor="middle" fill="`#111111`" font-weight="bold">Voltage number line, mV (svg_diagram)</text>  
<line x1="40" y1="90" x2="600" y2="90" stroke="`#333333`" stroke-width="2" />  
<line x1="55.6" y1="82" x2="55.6" y2="98" stroke="`#1b5fa8`" stroke-width="3" />  
<text x="55.6" y="140" text-anchor="middle" fill="`#1b5fa8`">E_K −95</text>  
<line x1="351" y1="84" x2="351" y2="96" stroke="`#333333`" stroke-width="2" />  
<text x="351" y="80" text-anchor="middle" fill="`#333333`">0</text>  
<line x1="559.6" y1="82" x2="559.6" y2="98" stroke="`#b5460f`" stroke-width="3" />  
<text x="559.6" y="140" text-anchor="middle" fill="`#b5460f`">E_Na +67</text>  
<circle cx="86.7" cy="90" r="6" fill="`#111111`" />  
<line x1="86.7" y1="83" x2="70" y2="55" stroke="`#777777`" />  
<text x="30" y="48" fill="`#111111`">rest −85</text>  
<circle cx="102" cy="90" r="5" fill="`#ffffff`" stroke="`#111111`" stroke-width="2" />  
<line x1="105" y1="84" x2="150" y2="55" stroke="`#777777`" />  
<text x="140" y="48" fill="`#111111`">pump just stopped −80</text>  
<line x1="90" y1="112" x2="505" y2="112" stroke="`#b5460f`" stroke-width="2" />  
<polygon points="513,112 501,106 501,118" fill="`#b5460f`" />  
<text x="300" y="130" text-anchor="middle" fill="`#b5460f`">open many Na⁺ channels → +52</text>  
</svg>

The K⁺ conductance is larger, so $V$ sits close to $E_K$.

#### Abstract: the permeability-weighted compromise

Each ion pulls $V$ toward its own Nernst potential, with a strength set by its conductance. $V$ settles where the **total charge flow is zero**:

$$
g_K(V-E_K)+g_{Na}(V-E_{Na})+I_{pump}=0
$$

$I_{pump}$ is the pump's net outward charge flow (3 out minus 2 in). Set it aside for a moment and rearrange:

$$
V \approx \frac{g_K E_K + g_{Na}E_{Na}}{g_K+g_{Na}}
$$

For the model cell:

$$
V\approx\frac{10(-95)+1(67)}{11}\approx-80\text{ mV}
$$

The pump's outward charge pushes $V$ about 5 mV further, to $-85$ mV.

**Invariant rule:** the more permeable an ion is, the closer $V$ lies to that ion's Nernst potential.

---

### First-Principles Mechanism & Misconceptions

#### The cell as a state machine

```mermaid
flowchart LR
    ATP["ATP supply"] --> PUMP["Pump: 3 Na+ out, 2 K+ in"]
    PUMP -->|"restores"| CONC["SLOW state: ion concentrations inside"]
    PUMP -->|"small direct share"| VOLT["FAST state: voltage V"]
    CONC -->|"sets E_Na and E_K"| VOLT
    PERM["Open channels: g_Na and g_K"] -->|"sets the weights"| VOLT
    VOLT -->|"driving force V minus E"| LEAK["Leak fluxes"]
    PERM --> LEAK
    LEAK -->|"gradually changes"| CONC
    CONC -->|"particle number moves water"| VOL["SLOW state: cell volume"]
    CONC -->|"more Na+ inside speeds the pump"| PUMP
```

The last arrow makes the steady state self-correcting. If Na⁺ builds up inside, the pump has more substrate and runs faster.

#### Why voltage is fast and concentrations are slow

Making a voltage requires separating only a tiny amount of charge across the thin membrane. Take a spherical cell of radius 10 µm. A standard membrane stores about 1 µF of charge-holding capacity (capacitance) per cm².

- Charge needed for 85 mV: about $1\times10^{-17}$ mol of ions.
- K⁺ inside the cell: about $6\times10^{-13}$ mol.
- Fraction that must move: about **0.002%**.

So changing which channels are open can shift $V$ within milliseconds, with concentrations essentially unchanged. Changing the concentrations means moving a large share of those ions, which takes far longer.

#### Worked Example 2: block the pump and follow the order

**Step 1, under a second.** $I_{pump}$ becomes zero, so $V$ moves from $-85$ to about $-80$ mV.

**Step 2, check the leaks at $-80$ mV.** K⁺ leaks out at $10\times15=150$ units. Na⁺ leaks in at $1\times147\approx150$ units. The charges cancel, so $V$ holds for the moment. The **concentrations do not**, because nothing returns these ions.

**Step 3, minutes onward.** Na⁺ rises inside and K⁺ falls. Both Nernst potentials shrink toward zero, and $V$ follows them.

**Step 4, how fast?** Assume a Na⁺ leak of 5 pmol per cm² per second (an illustrative value). For this cell, inside Na⁺ then rises by about 1 mM per minute. A rise of 28 mM takes at least half an hour.

| Time after block | Na⁺ in | K⁺ in | $E_{Na}$ | $E_K$ | $V$ |
| --- | --- | --- | --- | --- | --- |
| Before | 12 | 140 | +67 | −95 | −85 |
| Under 1 s | 12 | 140 | +67 | −95 | −80 |
| Over half an hour | 40 | 112 | +34 | −89 | −78 |
| Much later | 80 | 70 | +16 | −76 | −68 |

These are illustrative snapshots that hold the conductances and outside concentrations fixed.

**Step 5, volume.** The cell contains proteins and phosphate-bearing molecules that cannot leave. Normally the pump keeps throwing Na⁺ out, so outside NaCl **behaves as if it cannot enter** and balances those trapped particles.

Without the pump:

- Na⁺ enters.
- The less negative interior repels Cl⁻ less, so Cl⁻ enters too.
- The particle count inside rises, water follows, and the cell **swells**. It may eventually burst.

The table holds Na⁺ plus K⁺ constant to keep the voltage arithmetic simple. In the real process, a small excess of Na⁺ gain over K⁺ loss, matched by Cl⁻, drives the swelling.

#### Misconception 1

> [!question] Predict  
> A student says: "The resting potential is just the K⁺ equilibrium potential." If that were true, what net K⁺ flux would you measure, and what would blocking the pump eventually do?

> [!check]- Answer & Why  
> **Refute:** it would require zero net K⁺ flux. In the model cell $V=-85$ while $E_K=-95$, so K⁺ has a net outward leak and Na⁺ has a net inward leak. A true equilibrium would not need the pump, yet blocking the pump makes this cell run down.
>
> **Repair:** resting potential is a **steady state** that lies *near* $E_K$ because K⁺ conductance dominates. Continuing leaks are balanced by pump work.

#### Misconception 2

> [!question] Predict  
> Another student says: "The pump makes the voltage, so blocking it drops $V$ to zero at once." Which two quantities would have to change instantly for this to be true?

> [!check]- Answer & Why  
> **Refute:** most of $V$ comes from the Na⁺ and K⁺ concentration differences acting through selective channels. Both differences would have to vanish instantly, but large numbers of ions must leak across first.
>
> **Repair:** the pump contributes a small share **directly** (a few mV here) and a large share **indirectly**, by maintaining the gradients. The direct share disappears quickly. The indirect share fades over minutes to hours, depending on cell size and leakiness.

#### Boundary conditions

- The weighted average is a simplified model. It ignores ions interacting with each other and non-ideal electric fields inside the membrane. The more exact Goldman–Hodgkin–Katz equation puts permeabilities inside a logarithm and still idealizes both.
- It assumes you know the conductances at that moment. Channels that open or close change the weights.
- Cl⁻ has no pump in our model cell, so at rest it settles at $E_{Cl}=V$. Many real cells have other Cl⁻-moving machinery, which this model leaves out.
- The swelling prediction applies to cells without a rigid wall. A walled plant or bacterial cell builds up internal pressure that resists swelling.

---

### Contrasting Cases

| Case | What happens to $V$ | Net ion flux | Needs ATP to persist? | Verdict |
| --- | --- | --- | --- | --- |
| Artificial vesicle with only K⁺ channels, same K⁺ values, water already balanced | Sits at $E_K=-95$ | Zero | No | **Equilibrium** (non-example of pump–leak) |
| Resting model cell | Holds at $-85$ | Na⁺ and K⁺ leaks nonzero, cancelled by pump | Yes | **Steady state** |
| Same cell, $g_{Na}$ raised from 1 to 100 | Jumps toward $E_{Na}$, to about $+52$ | Large Na⁺ entry begins | Yes, and pump load rises if it lasts | **Perturbation**: fast $V$, slow concentrations |
| Same cell, more K⁺ channels open | Moves toward $E_K$ (hyperpolarizes) | Briefly more K⁺ leaves | Yes | **Perturbation** in the other direction |
| Same cell, Cl⁻ channels open | Stays at $-85$ | Zero net Cl⁻ | Unchanged | Cl⁻ is already at equilibrium |

The last row is the useful trap. Opening a channel does not by itself change the voltage. You must ask where that ion's Nernst potential lies relative to $V$.

#### Faded Example: raise extracellular K⁺

Replace 8 mM of outside Na⁺ with K⁺, so outside K⁺ goes from 4 to 12 mM. Total particle number stays the same, and the change in $E_{Na}$ is small enough to ignore.

> [!question] Fill in the blanks
>
> 1. New $E_K = 61.5\times\log_{10}(12/140)$, where the logarithm is $-1.07$. So $E_K=$ ____ mV.
> 2. Passive compromise: $V\approx[10(\_\_\_)+1(67)]/11=$ ____ mV.
> 3. Compared with $-80$ mV, the cell has ____ (depolarized or hyperpolarized).
> 4. The reason, given that no K⁺ channel opened or closed, is ____.

> [!check]- Answer & Why
>
> 1. $E_K\approx-66$ mV.
> 2. $V\approx[10(-66)+67]/11\approx-54$ mV.
> 3. **Depolarized**, by about 26 mV. The pump's direct share would still add a few negative mV.
> 4. The K⁺ concentration ratio became smaller, so less voltage is needed to hold K⁺ back. K⁺ dominates the weighting, so $V$ follows $E_K$ closely. The inside K⁺ concentration did not need to change measurably.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A resting cell's ion concentrations, voltage and volume are all constant. Explain why it still must spend ATP, and what goes wrong with each of the three if it cannot.

> [!check]- Answer & Why  
> Na⁺ leaks in and K⁺ leaks out continuously because $V$ equals neither $E_{Na}$ nor $E_K$. The pump cancels these leaks. Without it, the concentration differences run down gradually. $V$ loses a few mV at once and then drifts toward zero as $E_K$ and $E_{Na}$ shrink. Na⁺, Cl⁻ and water accumulate, so the cell swells.

> [!question] 2. Discrimination  
> Membrane voltage is $-85$ mV. Ion X has $E_X=-85$ mV. Ion Y has $E_Y=+67$ mV and can leak, yet its inside concentration has been constant for an hour. Which ion is at equilibrium? What happens to each if ATP runs out?

> [!check]- Answer & Why  
> X is at equilibrium because its driving force $V-E_X$ is zero. Y is in a steady state: it has a large driving force and leaks, so something energy-dependent must be removing it as fast as it enters. When ATP runs out, Y accumulates. X does not move at first, but as $V$ drifts, X is no longer balanced and redistributes. Constant concentration alone cannot distinguish equilibrium from steady state.

> [!question] 3. Novel transfer  
> Donated blood is stored for weeks at 4 °C. Predict what happens to K⁺ in the fluid around the red cells. Then predict the effect on a recipient's heart muscle voltage if a very large volume is infused rapidly. Give the causal chain.

> [!check]- Answer & Why  
> Cold slows the pump, an enzyme cycle with substantial activation barriers, much more than it slows passive leak. K⁺ therefore leaks out of the red cells and accumulates in the surrounding fluid, while Na⁺ rises inside them. Rapid large-volume infusion can raise the recipient's extracellular K⁺. That makes $E_K$ less negative in heart muscle cells, which depolarizes them. This can disturb heart rhythm.

> [!question] 4. Spiral link: the cell as a compartment  
> Earlier you described a cell as a sealed space with its own state variables. A toxin closes some K⁺ channels, lowering $g_K$ from 10 to 4 while $g_{Na}$ stays 1. Using the passive compromise, find the new $V$. Which state variables change within milliseconds, and which only over a much longer time?

> [!check]- Answer & Why  
> $V\approx[4(-95)+67]/5\approx-63$ mV, a depolarization from $-80$ mV. Na⁺ now carries a larger share of the weighting. Voltage changes within milliseconds because it needs very little charge movement. Na⁺, K⁺ and Cl⁻ concentrations and cell volume change much more slowly, if at all, because measurable change requires many ions and the water that follows them. The pump's direct share would shift the absolute voltage, but the direction from channel closure is toward less negative.

---

### Retention Anchors

**Primitives**

- Equilibrium: driving force $V-E=0$, so there is no net flux and no upkeep cost.
- Pump–leak steady state: leaks are nonzero and the pump cancels them.
- $V$ is a conductance-weighted compromise among Nernst potentials, plus a small direct pump share.

**Causal edges**

- Open a channel → $V$ moves toward that ion's $E$ (fast).
- Raise outside K⁺ → $E_K$ less negative → depolarization.
- Block the pump → small immediate depolarization → gradients run down → further depolarization → NaCl and water enter → swelling (slow).

**Refuted**

- "Resting potential is one ion's equilibrium potential." It is a steady state with continuing fluxes.
- "Blocking the pump instantly collapses the voltage." Large gradients take time to run down.

Next unit: how a cell spends these stored gradients to do other work.
