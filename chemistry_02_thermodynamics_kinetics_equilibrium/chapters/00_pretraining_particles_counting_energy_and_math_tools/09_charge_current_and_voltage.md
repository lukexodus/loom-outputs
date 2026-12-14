## Charge, Current, and Voltage

### Advance Organizer

**Where this fits.** The goal of this course is to predict what a chemical system will do. Part of that is electrochemistry, where a reaction pushes charge through a wire and a meter reads a number in volts. Before we can say what that number means, we need three measurable quantities: how much charge, how fast it flows, and how much energy each bit of charge carries.

**The problem this solves.** Words like "electricity", "power" and "juice" blur together. Here you will pin down three quantities, each with its own unit, and learn which ones are *amounts*, which are *rates*, and which are *energy per amount*. You already know how to track amounts (moles), rates (slope, change per time) and energy (kinetic and potential, conserved). This unit combines them.

**Refresher on what you already have.**

- *Ions* (from particles, bonds, and phases): atoms or molecules with extra or missing electrons, so they carry net charge.
- *Energy at the particle scale*: potential energy is stored by position or arrangement, kinetic energy is motion, and the total is conserved. Temperature tracks average particle kinetic energy.

> [!question] Entry Prediction  
> A 1.5 V battery is connected to a small bulb in a single loop of wire, and the bulb glows. A meter placed in the wire *before* the bulb reads 0.50 A (the unit is defined below, but it measures how much charge passes per second). An identical meter is placed in the wire *after* the bulb. Does it read (a) more than 0.50 A, (b) exactly 0.50 A, (c) less than 0.50 A because the bulb "uses up" some current? Commit to one and give a one-sentence reason.

> [!check]- Answer & Why  
> **(b) exactly 0.50 A.** The bulb converts *energy*, not charge. Every coulomb that enters the bulb also leaves it. Charge cannot pile up inside the filament or vanish, so the same amount passes each point every second. What changes across the bulb is the *energy each coulomb carries*, which is the idea behind voltage.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Picture the loop in the prediction: battery, wire, bulb, wire back to the battery. Inside the metal wire, countless electrons are free to drift. The battery nudges them all along the loop at once, like a ring-shaped pipe already full of marbles. Push one marble in at one end and a marble comes out the other end almost immediately.

Three questions describe what is going on:

1. **How much** charge moved? (an amount)
2. **How fast** is it moving? (a rate)
3. **How much energy** does each unit of charge deliver? (energy per amount)

#### Stage 2: Representational (table and diagram)

| Quantity | Symbol | Unit | Meaning | Kind |
| --- | --- | --- | --- | --- |
| Charge | $Q$ | coulomb (C) | The amount of electric charge. One electron carries $1.602\times10^{-19}\ \text{C}$ (negative). | Amount |
| Current | $I$ | ampere (A) | Charge passing a point per second: $1\ \text{A} = 1\ \text{C/s}$. | Rate |
| Voltage | $V$ | volt (V) | Energy per unit charge: $1\ \text{V} = 1\ \text{J/C}$. | Energy per amount |

```mermaid
flowchart LR
    B["Battery: adds 1.5 J to each coulomb"] -->|"0.50 A"| W1["Wire: almost no energy change"]
    W1 -->|"0.50 A"| L["Bulb: removes 1.5 J from each coulomb"]
    L -->|"0.50 A"| W2["Return wire: almost no energy change"]
    W2 -->|"0.50 A"| B
```

The current label is the *same* on every arrow, because charge is conserved around the loop. The energy per coulomb *changes* at the battery (up) and at the bulb (down).

#### Worked Example 1: From current to charge to particles

*The bulb runs at 0.50 A for 60 s. How much charge moves, and how many electrons is that?*

1. **Pick the relationship.** Current is charge per time, so charge is current times time: $Q = I\,t$. *Why:* $1\ \text{A}$ means $1\ \text{C}$ every second, so more seconds means more coulombs, a direct proportion.
2. **Substitute with units.** $Q = 0.50\ \text{C/s} \times 60\ \text{s} = 30\ \text{C}$. *Why:* the seconds cancel, leaving coulombs, which is a built-in unit check.
3. **Convert to electrons.** One electron has magnitude $1.602\times10^{-19}\ \text{C}$, so $N = \frac{30\ \text{C}}{1.602\times10^{-19}\ \text{C/electron}} = 1.87\times10^{20}\ \text{electrons}.$ *Why:* this is the same unit-tracked conversion as grams to moles to particles, with "coulombs per electron" as the conversion factor.
4. **Express as moles.** $\dfrac{1.87\times10^{20}}{6.022\times10^{23}\ \text{per mol}} = 3.1\times10^{-4}\ \text{mol}$ of electrons. *Why:* a gigantic particle count becomes a manageable mole amount, so charge and the mole are linked.

**A useful constant.** One mole of electrons carries $6.022\times10^{23}\times1.602\times10^{-19} \approx 9.65\times10^{4}\ \text{C}$, about 96,500 C. Keep it in mind. Later it connects what happens to particles in a reaction to what a meter measures.

#### Worked Example 2: From charge and voltage to energy

*Those 30 C pass through the bulb with 1.5 V across it. How much energy is delivered?*

1. **Read the definition.** $1\ \text{V} = 1\ \text{J/C}$, so each coulomb delivers 1.5 J here. *Why:* voltage *is* "energy per coulomb," so energy is voltage times the number of coulombs: $E = Q\,V$.
2. **Substitute.** $E = 30\ \text{C} \times 1.5\ \text{J/C} = 45\ \text{J}$.
3. **Trace the energy.** The battery's contents lose 45 J of chemical potential energy. The bulb gains 45 J, which leaves as light and as extra kinetic energy of the filament's particles. *Why:* conservation of energy requires the energy lost and gained to match.

#### Stage 3: Abstract invariants

$$
Q = I\,t \qquad E = Q\,V \qquad \Rightarrow \qquad E = I\,V\,t
$$

Rearranged for other unknowns: $I = Q/t$, $t = Q/I$, $V = E/Q$, $Q = E/V$.

---

#### Faded Example A (one step left to you)

> [!question] Faded Example A  
> A 12 V supply drives a steady 2.0 A for 10 minutes.
>
> 1. Convert time to seconds: $t = $ ___ s.
> 2. Charge: $Q = I,t = $ ___ C.
> 3. Energy: $E = Q,V = $ ___ J, then convert to kJ.

> [!check]- Answer & Why
>
> 1. $10\ \text{min} \times 60 = 600\ \text{s}$. The ampere has seconds built in, so time must be in seconds.
> 2. $Q = 2.0\ \text{C/s} \times 600\ \text{s} = 1200\ \text{C}$.
> 3. $E = 1200\ \text{C} \times 12\ \text{J/C} = 14{,}400\ \text{J} = 14.4\ \text{kJ}$.   
>    A common slip is leaving time in minutes, which gives a charge 60 times too small.

#### Faded Example B (you choose the steps)

> [!question] Faded Example B  
> A 9.0 V battery delivers a total of 2700 J of energy to a device. (a) How much charge passed through the device? (b) If the current was steady at 0.25 A, how long did it run, in minutes?

> [!check]- Answer & Why  
> (a) Rearrange $E = QV$: $Q = E/V = 2700\ \text{J} / 9.0\ \text{J/C} = 300\ \text{C}$.   
> (b) Rearrange $Q = It$: $t = Q/I = 300\ \text{C} / 0.25\ \text{C/s} = 1200\ \text{s} = 20\ \text{min}$.   
> Both steps are the same two relationships used in different directions. Joules per (joules per coulomb) leaves coulombs, and coulombs per (coulombs per second) leaves seconds, so the units confirm each step.

---

### First-Principles Mechanism & Misconceptions

**Why current is the same all the way around.** Charge cannot be created or destroyed, and a wire in steady operation cannot accumulate extra charge. Whatever number of coulombs enters any piece of the loop each second must leave it each second. This is conservation, the same bookkeeping principle you used when balancing atoms and charge.

**Why voltage is energy per charge.** Think of a ball held higher in a gravitational field. It has more potential energy, and the *difference* in height tells you how much energy it gives up when it falls. Charge in an electric field behaves the same way. A battery lifts each coulomb to a higher energy level, and the bulb lets it "fall" back, releasing that energy. Voltage measures the size of the lift, in joules per coulomb.

**Boundary conditions.**

- **Voltage is always between two points.** "The wire is at 9 V" means nothing until you say "compared with where." A bird sitting on a single bare wire has both feet at nearly the same point, so there is almost no voltage difference across its body and almost no current through it. (Do not test this.)
- **Direction convention.** Current is defined as the direction positive charge would move. In metal wires the electrons actually drift the *opposite* way. The numbers $I$ and $Q$ are the same either way.
- **Charge carriers vary.** In metals the carriers are electrons. In salt water they are ions: $\text{Na}^+$ and $\text{Cl}^-$ moving in opposite directions both count toward current. A $\text{Cu}^{2+}$ ion carries $2\times1.602\times10^{-19} = 3.204\times10^{-19}\ \text{C}$.
- **Steady operation only.** The simple relationships above assume constant $I$ and $V$. If either changes, break the time into small pieces and add.

#### Misconception 1: "Current is used up as it goes around"

**Predict.** If the bulb really consumed current, a meter after the bulb would read less than the one before it.

**Refute.** Take the entry prediction. Both meters read 0.50 A. If current were used up, charge would have to disappear in the filament, and then the wire into the bulb would have to keep stuffing in new charge that never comes out. Charge is not destroyed anywhere in the loop, so there is nothing to "use up."

**Repair.** What gets used up is **energy**, not charge. Each coulomb enters the bulb carrying 1.5 J more than it leaves with. The coulombs keep circulating, and the battery's chemical energy is what runs down. The corrected sentence is: *the same current flows through every part of a single loop, while the energy per coulomb drops across the bulb.*

#### Misconception 2: "Voltage is the amount of charge stored"

**Predict.** A big D battery and a small AAA battery are both labelled 1.5 V. If voltage meant "how much charge," they would hold the same amount.

**Refute.** The D cell can push roughly ten times more total charge through a circuit than the AAA, yet both read 1.5 V. In the other direction, a rubbed plastic comb can reach thousands of volts while holding only about $10^{-8}\ \text{C}$. Its total energy is $E = QV = 10^{-8}\ \text{C} \times 5000\ \text{V} = 5\times10^{-5}\ \text{J}$, which is tiny. High voltage with tiny charge means tiny energy.

**Repair.** Charge ($Q$) is the *amount*. Voltage ($V$) is the *energy each unit of that charge carries*. Total energy needs both: $E = QV$. A battery's voltage is set by its chemistry, and how long it lasts is set by how much charge it can deliver.

---

### Contrasting Cases

| Case | Charge moved | Voltage | Energy ($QV$) | What it teaches |
| --- | --- | --- | --- | --- |
| **A.** AA battery and bulb, 0.50 A for 60 s | 30 C | 1.5 V | 45 J | Moderate charge times a small voltage gives a useful amount of energy. |
| **B.** Static spark from a comb | $\sim10^{-8}$ C | $\sim5000$ V | $\sim5\times10^{-5}$ J | Huge voltage with tiny charge gives tiny energy: voltage is not an amount. |
| **C.** Salt water, 0.10 A for 100 s | 10 C | any | 10 C $\times V$ | Same $Q = It$, but ions of both signs carry the charge. |
| **Non-example 1.** A battery sitting on a shelf | 0 C | 1.5 V | 0 J delivered | Voltage can exist with no current, because no path means no flow. |
| **Non-example 2.** "This wire is at 12 V" | n/a | undefined | n/a | One point has no voltage by itself. Voltage needs a second point. |

**Pattern across the cases.** In every working case, **current times time** gives the charge, and **charge times voltage** gives the energy. The non-examples fail because voltage alone is not current, and a single point is not a voltage.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, define coulomb, ampere and volt. Write the formula linking each pair of quantities. Then explain why a voltage statement always needs two points.

> [!check]- Answer & Why  
> A **coulomb** is a unit of charge (one electron is $1.602\times10^{-19}$ C in magnitude). An **ampere** is one coulomb passing a point per second, so $Q = It$. A **volt** is one joule of energy per coulomb, so $E = QV$. Voltage is a *difference* in energy per coulomb between two places, like a height difference for a ball. A single point has no "difference," so one point alone gives no voltage.

> [!question] 2. Discrimination  
> Which statement is wrong, and why?   
> (a) A 2.0 A current enters a resistor and 2.0 A leaves it.   
> (b) A 9 V battery stores 9 coulombs of charge.   
> (c) A device that takes 1 J of energy from each coulomb that passes through has 1 V across it.

> [!check]- Answer & Why  
> **(b) is wrong.** Voltage is energy per coulomb, not a count of stored coulombs. A 9 V battery can deliver thousands of coulombs. (a) is correct because charge is conserved and current is not used up. (c) is the definition $1\ \text{V} = 1\ \text{J/C}$.

> [!question] 3. Novel transfer  
> A steady 0.20 A flows through a salt solution for 965 s, with 3.0 V across it. Use $9.65\times10^4\ \text{C}$ per mole of electron charge.   
> (a) How much charge moves?   
> (b) How many moles of electron-sized charge is that?   
> (c) How much energy is delivered?   
> (d) If all of the charge were carried by $2+$ ions, how many moles of ions passed a point?

> [!check]- Answer & Why  
> (a) $Q = It = 0.20 \times 965 = 193\ \text{C}$.   
> (b) $193 / 96{,}500 = 2.0\times10^{-3}\ \text{mol}$.   
> (c) $E = QV = 193 \times 3.0 = 579\ \text{J}$.   
> (d) Each $2+$ ion carries two units of charge, so $2.0\times10^{-3}/2 = 1.0\times10^{-3}\ \text{mol}$ of ions. This is the same mole-ratio logic as balancing with coefficients, with charge per ion as the ratio.

> [!question] 4. Spiral link (ch00.it04: Energy, Temperature, and Heat at the Particle Scale)  
> In Worked Example 2 the battery gave up 45 J. Energy is conserved, so where did it go? What would a thermometer on the filament show, and why?

> [!check]- Answer & Why  
> The energy did not vanish. The battery's chemical potential energy became light plus extra kinetic energy of the filament's particles, and some of that energy then moves outward into the surroundings air as heat (energy in transit). A thermometer on the filament would show a **higher** Kelvin temperature, because temperature tracks the average kinetic energy of the particles. Both the energy and the charge are conserved, but only the energy changes form.

---

### Retention Anchors

**Primitives**

- $Q$ (coulombs, C) is an amount. $I$ (amperes, A) is a rate, with $1\ \text{A} = 1\ \text{C/s}$. $V$ (volts, V) is energy per charge, with $1\ \text{V} = 1\ \text{J/C}$.
- One electron has $1.602\times10^{-19}\ \text{C}$ of charge. One mole of electrons carries about $9.65\times10^4\ \text{C}$.

**Causal edges**

- $Q = It$ and $E = QV$, so $E = IVt$.
- Charge is conserved, so current is the same at every point in a single loop.
- Voltage is a difference in potential energy per charge, so it is always measured between two points.
- Energy is conserved, so the energy lost by the battery equals the energy gained by the bulb: $E = QV$ for both.

**Refuted misconceptions**

- ❌ *Current is used up around the circuit.* ✅ Current is constant around a single loop. **Energy per coulomb** drops across the bulb.
- ❌ *Voltage is the amount of charge stored.* ✅ Voltage is **energy per unit charge**. Total energy needs charge times voltage.

**Preview.** Next, ch01.it01 introduces the system, its surroundings, and the first law, which will formalize the energy bookkeeping you just used informally.
