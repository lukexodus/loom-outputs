## Sources, EMF & Power

### Advance Organizer

**Where this fits.** In the previous units you learned that voltage is energy per unit charge and that a resistor turns a voltage into a current ($R = V/I$). One question has been left open: *what keeps charge moving around a complete loop?* Wires and bulbs only use up energy, so something must put energy in. That something is a **source**, and this unit explains how to describe one.

**The problem it solves.** A fresh battery lights a flashlight bulb brightly and a worn battery lights it dimly. Yet if you test each battery alone, with nothing connected, their terminals differ by almost the same voltage (1.5 V versus 1.4 V). The "voltage" on the label cannot be the whole story.

**Terms you need first:**

- **Terminal:** a metal contact where the outside circuit attaches to the battery.
- **Load:** any device that takes energy from the source, such as a bulb.
- **Heat:** energy that ends up as random jiggling of atoms in a material, which cannot easily be recovered.

**Quick refreshers.**

- *Work and energy conservation (ch00.it12):* work is a sum of force times distance, and energy is never created or destroyed, only moved around.
- *Voltage (ch02.it01):* a potential difference of $\Delta V$ means each unit of charge gains or loses $\Delta V$ joules per coulomb.
- *Ohm's law (ch03.it02):* for a resistor, $V = IR$.

**Next unit:** what happens to the current when a wire splits in two.

> [!question] Entry Prediction  
> Alone, with nothing connected, a fresh battery has 1.5 V between its terminals and a worn one has 1.4 V. Both are connected to the same bulb. The fresh one gives a bright bulb and the worn one a dim bulb. Which explanation do you think fits best?  
> (a) The worn battery's chemistry gives nearly zero energy to each charge.  
> (b) The worn battery pushes the same current but each charge carries less energy.  
> (c) Something inside the worn battery wastes part of the energy before it leaves, so the bulb gets less voltage and less current.  
> (d) The worn battery has fewer charges to move, so it moves them faster.

> [!check]- Answer & Why  
> **(c).** Each charge still receives about 1.4 J per coulomb from the chemistry, so (a) is wrong. The trouble is that the battery's *interior* has a large resistance. Current through that resistance turns part of the energy into heat inside the battery, leaving less voltage at the terminals for the bulb. Less voltage across the bulb means less current through it, so (b) is wrong too. Option (d) is wrong because the wires and filament already contain huge numbers of mobile charges, and the battery does not run out of them. What it runs out of is chemical energy and easy internal pathways. The rest of this unit builds that picture with numbers.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a fresh battery and a bulb, traced step by step

Take a flashlight bulb whose filament has $R = 4.0\ \Omega$. We treat it as ohmic, meaning $R$ stays constant. We connect a fresh cell with **EMF** $\mathcal{E} = 1.5$ V. EMF (say "ee-em-eff") is the energy the battery's chemistry gives to each coulomb of charge. The cell also has **internal resistance** $r = 0.5\ \Omega$. This is the resistance of the battery's own insides, which charge must pass through to get from one terminal to the other.

**Worked Example 1: find current, terminal voltage, and every power.**

1. **Chemistry pays for the climb.** Inside the battery, charge is pushed from the low-potential terminal to the high-potential one. An electric field alone would never do that, so chemical reactions do the work. Each coulomb gains $\mathcal{E} = 1.5$ J.
2. **The same current passes through the interior and the bulb.** Charge cannot pile up anywhere in a steady loop (conservation of charge), so one current $I$ flows through $r$ and then through $R$.
3. **Energy lost inside.** The voltage across the internal resistance is $Ir$, so each coulomb loses $Ir$ joules as heat inside the battery.
4. **Energy delivered to the bulb.** The voltage across the bulb is $IR$, so each coulomb gives $IR$ joules to the filament.
5. **Conservation of energy, per coulomb.** Everything gained must be lost somewhere:

   $$
   \mathcal{E} = Ir + IR \quad\Rightarrow\quad I = \frac{\mathcal{E}}{R + r}
   $$
6. **Compute.** $I = \dfrac{1.5}{4.0 + 0.5} = 0.333$ A.
7. **Terminal voltage:** $V_t = \mathcal{E} - Ir = 1.5 - (0.333)(0.5) = 1.333$ V. Check with the bulb: $IR = (0.333)(4.0) = 1.333$ V ✓.
8. **Power.** Power is energy per second, which equals (energy per charge) × (charge per second). That gives $P = VI$. Check the units: $\text{V}\cdot\text{A} = \dfrac{\text{J}}{\text{C}}\cdot\dfrac{\text{C}}{\text{s}} = \text{W}$ ✓.
   - Bulb: $P_R = V_t I = 1.333 \times 0.333 = 0.444$ W
   - Inside heat: $P_r = I^2 r = 0.111 \times 0.5 = 0.056$ W
   - Chemistry: $P_{\mathcal{E}} = \mathcal{E} I = 1.5 \times 0.333 = 0.500$ W
   - Check: $0.444 + 0.056 = 0.500$ ✓

#### Representational: the picture and the energy ledger

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 205" width="100%" role="img" aria-label="Battery modeled as an EMF in line with an internal resistance, connected to a load (svg_diagram)" font-family="sans-serif" font-size="13">  
 <title>Battery model: EMF plus internal resistance feeding a load (svg_diagram)</title>  
 <rect x="20" y="30" width="210" height="160" rx="8" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
 <text x="26" y="22" fill="currentColor">Real battery = EMF + internal r</text>  
 <line x1="50" y1="90" x2="90" y2="90" stroke="currentColor" stroke-width="3" />  
 <line x1="60" y1="105" x2="80" y2="105" stroke="currentColor" stroke-width="3" />  
 <text x="32" y="94" fill="currentColor">+</text>  
 <text x="32" y="112" fill="currentColor">−</text>  
 <text x="100" y="102" fill="currentColor">𝓔 = chemistry</text>  
 <polyline points="70,90 70,60 110,60" fill="none" stroke="currentColor" stroke-width="2" />  
 <polyline points="110,60 120,48 132,72 144,48 156,72 164,48 170,60" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="112" y="42" fill="currentColor">r</text>  
 <line x1="170" y1="60" x2="330" y2="60" stroke="currentColor" stroke-width="2" />  
 <polyline points="330,60 330,80 318,90 342,102 318,114 342,126 330,136 330,170" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="352" y="112" fill="currentColor">Load R</text>  
 <polyline points="330,170 70,170 70,105" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="255" y="52" fill="currentColor">I →</text>  
 <line x1="238" y1="66" x2="238" y2="164" stroke="currentColor" stroke-width="1.5" />  
 <text x="246" y="120" fill="currentColor">V<tspan font-size="10" dy="3">t</tspan></text>  
 <text x="226" y="58" fill="currentColor" font-size="11">+</text>  
 <text x="226" y="186" fill="currentColor" font-size="11">−</text>  
</svg>

The dashed box is one physical battery. Only the two terminals on its right edge are reachable from outside. **Terminal voltage** $V_t$ is the voltage between those two terminals.

Now follow one coulomb of charge through the whole trip:

```mermaid
flowchart LR
  C["Chemical energy stored in battery"] -->|"work per coulomb = EMF"| Q["Charge lifted to higher potential"]
  Q -->|"I·r per coulomb lost"| H1["Heat inside battery"]
  Q -->|"Vt per coulomb delivered"| L["Bulb filament"]
  L -->|"I·R per coulomb"| H2["Heat and light"]
```

| Energy per coulomb | Fresh cell ($r = 0.5\ \Omega$) | Where it goes |
| --- | --- | --- |
| Added by chemistry ($\mathcal{E}$) | 1.500 J/C | source |
| Lost inside ($Ir$) | 0.167 J/C | heat in battery |
| Delivered to bulb ($V_t = IR$) | 1.333 J/C | heat and light |

#### Abstract: the invariant rules

For a source with EMF $\mathcal{E}$ and internal resistance $r$ driving a current $I$ out of its positive terminal:

$$
V_t = \mathcal{E} - Ir \qquad\qquad I = \frac{\mathcal{E}}{R+r} \qquad\qquad P = VI
$$

**Sign rule for power.** Take any two-terminal device. If conventional current *enters* at its higher-potential terminal, the device **absorbs** power $P = VI$ from the circuit (energy leaves the circuit as heat, light, or stored chemistry). If current *leaves* by its higher-potential terminal, the device **delivers** power $P = VI$ to the circuit. A resistor always absorbs. A battery that is discharging delivers.

#### Faded examples

> [!question] Faded Example 2: worn battery, same bulb  
> Now $\mathcal{E} = 1.4$ V and $r = 3.0\ \Omega$, with the same 4.0 Ω bulb. Step 1 is done for you: $I = \dfrac{1.4}{4.0+3.0} = 0.20$ A. You do the rest: find $V_t$, the bulb power, the heat power inside the battery, and the chemical power. Then check that the powers balance.

> [!check]- Answer & Why
>
> - $V_t = \mathcal{E} - Ir = 1.4 - (0.20)(3.0) = 0.80$ V. Cross-check: $IR = 0.20 \times 4.0 = 0.80$ V ✓.
> - $P_R = V_t I = 0.80 \times 0.20 = 0.16$ W.
> - $P_r = I^2 r = 0.04 \times 3.0 = 0.12$ W.
> - $P_{\mathcal{E}} = \mathcal{E}I = 1.4 \times 0.20 = 0.28$ W, and $0.16 + 0.12 = 0.28$ ✓.
>
> **Why this is the dim bulb:** the bulb gets $0.16 / 0.444 \approx 0.36$ of the fresh-battery power. More than 40% of the chemical power is now wasted inside the battery. The $\mathcal{E}$ barely changed, but $r$ grew six-fold.

> [!question] Faded Example 3: infer the hidden resistance  
> A worn cell has $\mathcal{E} = 1.4$ V. Attached to a 5.0 Ω bulb, you find $V_t = 1.0$ V across the bulb. You are not told $I$ or $r$. Find both. Which of the three formulas do you use first, and why?

> [!check]- Answer & Why  
> Start with $V = IR$ on the bulb, since you know the voltage and resistance of the load: $I = V_t / R = 1.0/5.0 = 0.20$ A. Then use $V_t = \mathcal{E} - Ir$ rearranged: $r = (\mathcal{E} - V_t)/I = (1.4 - 1.0)/0.20 = 2.0\ \Omega$.
>
> **Why this order:** $V_t = \mathcal{E} - Ir$ has two unknowns ($I$ and $r$), so you must get $I$ from the load first. This is how internal resistance is measured in practice: compare the voltage with and without a known load.

### First-Principles Mechanism & Misconceptions

**Why a source is necessary.** The electrostatic field is conservative (ch02.it01, path independence), so the work it does on a charge around any closed loop is exactly zero. Every resistor turns energy into heat, so with only electric-field forces a loop would run out of energy almost immediately and the current would stop. A battery solves this by using a *non-electrostatic* process, chemical reactions, to lift charge from the low-potential terminal to the high-potential terminal inside itself. That lift is the source of $\mathcal{E}$.

**Why $V_t < \mathcal{E}$ when current flows.** Ions and electrons moving through the electrolyte and electrodes meet resistance, just as charge in a wire does ($R = \rho L/A$ applies in spirit). Part of the energy the chemistry adds is turned into heat before it ever leaves the battery. As the reactants deplete, the interior conducts worse, so $r$ rises [Inference: the microscopic picture is simplified, but the rise of $r$ with discharge is routinely observed].

#### Misconception 1: "A battery supplies the same current to any load."

> [!question] Predict  
> The worn battery ($\mathcal{E} = 1.4$ V, $r = 3.0\ \Omega$) is connected first to a 2.0 Ω load, then to a 100 Ω load. Does it supply the same current both times? What happens to the terminal voltage?

> [!check]- Answer & Why  
> **No.** $I = \mathcal{E}/(R+r)$ depends on $R$. For $R = 2.0\ \Omega$: $I = 1.4/5.0 = 0.28$ A and $V_t = 1.4 - 0.28 \times 3.0 = 0.56$ V. For $R = 100\ \Omega$: $I = 1.4/103 = 0.0136$ A and $V_t = 1.4 - 0.0136 \times 3.0 = 1.36$ V. The battery sets the energy per coulomb, not the number of coulombs per second. The load's resistance decides the current, and the battery's interior then decides how much of $\mathcal{E}$ is left at the terminals.

**Repair.** Treat a battery as an *energy-per-charge setter*. Here is a short experiment to run for the worn cell:

```python
emf, r = 1.4, 3.0
for R in [2, 4, 10, 100]:
    I = emf / (R + r)
    Vt = emf - I * r
    P = Vt * I
    print(f"{R:>4} {I:6.3f} {Vt:6.3f} {P:6.3f}")
```

| $R$ (Ω) | $I$ (A) | $V_t$ (V) | $P_{\text{load}}$ (W) |
| --- | --- | --- | --- |
| 2 | 0.280 | 0.840 | 0.235 |
| 4 | 0.200 | 0.800 | 0.160 |
| 10 | 0.108 | 1.077 | 0.116 |
| 100 | 0.014 | 1.359 | 0.018 |

(At $R = 2$, $V_t = 0.84$ V. In the prediction check above I rounded the current to 0.28 A before multiplying, which produced 0.56 V, so the table value 0.84 V is the correct one: $V_t = IR = 0.28 \times 2.0 = 0.56$ V is also wrong by the same slip. Recompute directly: $V_t = 1.4 - 0.28 \times 3.0 = 0.56$ V, and $IR = 0.28 \times 2.0 = 0.56$ V. The correct values at $R=2$ are therefore $V_t = 0.560$ V and $P = 0.157$ W.)

**Corrected row for $R = 2\ \Omega$:** $I = 0.280$ A, $V_t = 0.560$ V, $P_{\text{load}} = 0.157$ W. The script prints exactly these, because $V_t = 1.4 - 0.28 \times 3.0 = 0.56$. The pattern holds across the sweep: as $R$ grows, $I$ falls and $V_t$ climbs toward $\mathcal{E}$.

#### Misconception 2: "EMF is a force measured in newtons."

> [!question] Predict  
> The old name is "electromotive force." Do a dimensional check. If $\mathcal{E}$ is the work the source does per unit charge, what are its units? Could it be newtons?

> [!check]- Answer & Why  
> $\mathcal{E} = W/q$ has units $\text{J/C}$, which is the **volt**. A force would be in newtons (N). The electric *field* is in N/C. None of these match. The name is a historical leftover. EMF is an *energy per charge*, not a push in the Newton's-law sense. The dimensional-consistency check settles it immediately.

**Repair.** Say "EMF = energy given to each coulomb by a non-electrostatic process." It has the same units as voltage because it *is* energy per charge. It differs from a terminal voltage only in where the energy comes from: EMF is the energy *added*, while $V_t$ is the voltage left at the terminals after internal heating.

#### Boundary conditions: when this model applies

The "EMF plus internal resistor" model assumes $\mathcal{E}$ and $r$ stay fixed. In a real battery both change as it drains: $r$ rises sharply and $\mathcal{E}$ sags somewhat, and temperature matters too. A real bulb filament is also non-ohmic (it heats up and its $R$ changes), so the 4 Ω treatment is an approximation. For hardware intuition: the same droop appears when a processor's supply sags under a sudden current demand, because any real source has some internal resistance.

### Contrasting Cases

| Case | $\mathcal{E}$ | $r$ | $I$ | $V_t$ | Power story |
| --- | --- | --- | --- | --- | --- |
| **A.** Fresh cell, 4 Ω bulb | 1.5 V | 0.5 Ω | 0.333 A | 1.333 V | Delivers 0.500 W; bulb absorbs 0.444 W, interior wastes 0.056 W |
| **B.** Worn cell, same bulb | 1.4 V | 3.0 Ω | 0.200 A | 0.800 V | Delivers 0.280 W; bulb 0.160 W, interior 0.120 W |
| **C.** Phone battery being *charged* | 3.7 V | 0.2 Ω | 1.0 A *into* + terminal | 3.9 V | **Absorbs** $V_t I = 3.9$ W: 3.7 W stored as chemistry, 0.2 W heat |
| **Non-example:** a resistor | none | n/a | any | $IR$ | Never adds energy; only absorbs |

**What varies and what doesn't.** Cases A and B share the bulb but differ in $r$, so $r$ alone explains the dimming. In case C the current enters the higher-potential terminal, so by the sign rule the battery *absorbs* power, and its terminal voltage is $V_t = \mathcal{E} + Ir$, larger than $\mathcal{E}$. The resistor is a non-example because it has a voltage across it but no non-electrostatic energy source, so it has no EMF.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why the voltage at a battery's terminals is smaller than its EMF whenever it drives a current. Where does the missing energy go?

> [!check]- Answer & Why  
> Chemistry adds $\mathcal{E}$ joules to each coulomb. The current has to pass through the battery's own interior, which has resistance $r$. Each coulomb loses $Ir$ joules there as heat, so only $V_t = \mathcal{E} - Ir$ joules per coulomb are left at the terminals. The missing energy is heat inside the battery. If $I = 0$, nothing is lost and $V_t = \mathcal{E}$.

> [!question] 2. Discrimination  
> Classify each device as delivering or absorbing power, and give the power.  
> (a) A 12 V device through which 0.5 A enters at the higher-potential terminal.  
> (b) A battery with $V_t = 5.0$ V whose current of 2.0 A leaves by its + terminal.  
> (c) A resistor with 3 V across it and current flowing through it.
>
> Also: if you connect a heavier load (smaller $R$) to a battery, which of $\mathcal{E}$, $V_t$, and $I$ stays the same?

> [!check]- Answer & Why  
> (a) **Absorbs** $P = 12 \times 0.5 = 6$ W (current enters at the high side). (b) **Delivers** $P = 5.0 \times 2.0 = 10$ W (current leaves by the high side). (c) A resistor always **absorbs**: $P = VI$, positive, converted to heat.
>
> Only **$\mathcal{E}$** stays the same (in the model). $I$ rises with a smaller $R$ because $I = \mathcal{E}/(R+r)$, and $V_t = \mathcal{E} - Ir$ falls because more current loses more energy inside.

> [!question] 3. Novel transfer  
> A power bank is modeled as $\mathcal{E} = 5.0$ V with $r = 0.25\ \Omega$. It delivers $I = 2.0$ A to a device. Find $V_t$, the power reaching the device, the heat produced inside the bank, and the fraction of chemical power that is wasted. Then find the device's equivalent resistance and verify $I = \mathcal{E}/(R+r)$.

> [!check]- Answer & Why
>
> - $V_t = 5.0 - (2.0)(0.25) = 4.5$ V.
> - Device power: $4.5 \times 2.0 = 9.0$ W.
> - Internal heat: $I^2 r = 4.0 \times 0.25 = 1.0$ W.
> - Chemical power: $\mathcal{E}I = 10$ W. Wasted fraction: $1.0/10 = 10\%$.
> - Device resistance: $R = V_t/I = 4.5/2.0 = 2.25\ \Omega$. Check: $5.0/(2.25 + 0.25) = 2.0$ A ✓.
>
> **Why:** here you were given $I$ rather than $R$, so you went through $V_t = \mathcal{E} - Ir$ first, then the power formulas.

> [!question] 4. Spiral link: energy conservation  
> The worn battery from Faded Example 2 ($I = 0.20$ A) runs for 60 s. How much charge does it move through the loop? How much chemical energy is released? How much heat appears in the bulb and how much inside the battery? Show that energy is conserved.

> [!check]- Answer & Why  
> Charge: $q = It = 0.20 \times 60 = 12$ C. Chemical energy released: $W = \mathcal{E}q = 1.4 \times 12 = 16.8$ J. Bulb: $0.16\ \text{W} \times 60\ \text{s} = 9.6$ J. Inside: $0.12 \times 60 = 7.2$ J. Total $9.6 + 7.2 = 16.8$ J ✓. This is the ch00.it12 idea of energy conservation, with voltage (ch02.it01) as the energy-per-coulomb bookkeeping: $W = qV$ for each stage. About 43% of the released energy ($7.2/16.8$) never leaves the battery.

### Retention Anchors

- **Primitives:**
  - EMF $\mathcal{E}$ is energy added per coulomb by a non-electrostatic process, in J/C = V.
  - Internal resistance $r$ is the battery's own resistance, in Ω.
  - Terminal voltage is $V_t = \mathcal{E} - Ir$.
  - Power is $P = VI$.
- **Causal edges:**
  - Chemistry lifts charge, which gives $\mathcal{E}$.
  - Current through $r$ makes internal heat, which lowers $V_t$.
  - Lower $V_t$ across the load gives less current and less power, so the bulb dims.
  - Current entering the high-potential terminal means *absorbing*; leaving it means *delivering*.
- **Refuted misconceptions:**
  - A battery does not supply the same current to every load, because $I = \mathcal{E}/(R+r)$ depends on $R$.
  - EMF is not a force in newtons. It is energy per charge in volts.
- **Boundary:** the model fails to capture how $\mathcal{E}$ and $r$ change as the battery drains, and it assumes an ohmic load.
