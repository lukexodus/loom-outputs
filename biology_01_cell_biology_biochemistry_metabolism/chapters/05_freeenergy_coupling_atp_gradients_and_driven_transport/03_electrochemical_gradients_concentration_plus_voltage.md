## Electrochemical Gradients: Concentration Plus Voltage

### Advance Organizer

**Where you are:** Chapter 5, on free-energy coupling. You have seen ATP hydrolysis pay for uphill reactions. Moving a charged particle across a membrane can also cost or release free energy, and this unit shows how to calculate which.

**Three refreshers:**

- **Equilibrium and ΔG:** ΔG is the free-energy change of a process as conditions stand now. A negative value favors the forward direction, and zero means no net change.
- **Charge and voltage:** Voltage is energy per unit charge, so moving charge across a voltage difference costs or releases energy.
- **Channels:** A channel is a gated, selective pore that lets a particular ion cross but never pushes it uphill by itself.

**Words used here:**

| Term | Plain meaning |
| --- | --- |
| Ion | A charged atom or molecule, such as $\mathrm{K^+}$, $\mathrm{Na^+}$, or $\mathrm{Cl^-}$ |
| Gradient | A difference between two places |
| Membrane voltage, $V_m$ | Electrical potential **inside minus outside**, in millivolts (mV) |
| Net flux | Ions crossing one way minus ions crossing the other way, per unit time |
| mM | Millimolar, a concentration of $10^{-3}$ mol per liter |

**Problem solved:** An ion is pushed by two things at once, its concentration difference and the voltage. These can agree or oppose each other. You need one number that adds them.

> [!question] Entry Prediction  
> A cell has $\mathrm{K^+}$ at 140 mM inside and 5 mM outside. Its inside is at $-70$ mV relative to outside. A $\mathrm{K^+}$ channel opens.
>
> 1. Is net $\mathrm{K^+}$ movement inward, outward, or zero?
> 2. If the voltage were free to change and only $\mathrm{K^+}$ could cross, would movement continue until inside and outside concentrations were equal?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Outward, but weakly.** The concentration difference pushes $\mathrm{K^+}$ out. The negative interior pulls the positive ion back in. At these values the outward push is a little larger.
> 2. **No.** Each departing $\mathrm{K^+}$ makes the inside more negative, which strengthens the pull back. Net movement stops when the two effects cancel, while the concentrations are still very unequal.

### Concrete-to-Abstract Model

#### A grounded case

Picture a sealed membrane bag (a compartment):

- Inside is 140 mM $\mathrm{K^+}$, paired with negative ions that cannot cross.
- Outside is 5 mM $\mathrm{K^+}$, plus enough other non-crossing solute that water does not rush in.
- The membrane contains only $\mathrm{K^+}$ channels.
- At the start, $V_m = 0$ mV.

**First moment.** Ions move by random thermal steps. More $\mathrm{K^+}$ ions sit at the inner mouth of the channel, so more happen to cross outward than inward. This is the random-walk idea from Chapter 3: net flux appears without any force aimed at an individual ion.

**Then charge builds up.** Each net departure carries one positive charge out and leaves a negative partner behind. The inside becomes negative. Now there *is* a force on each ion: the voltage pulls $\mathrm{K^+}$ inward.

**Finally, balance.** The voltage grows until inward and outward crossings occur at equal rates.

#### The causal state machine

```mermaid
flowchart TD
    A["Start: K+ 140 mM inside, 5 mM outside<br/>Membrane voltage 0 mV"] --> B["More K+ crosses outward than inward"]
    B --> C["Positive charge leaves, negative partners stay<br/>Inside becomes more negative"]
    C --> D{"Does voltage now balance<br/>the concentration difference?"}
    D -- "No" --> B
    D -- "Yes" --> E["Equilibrium: net K+ flux is zero<br/>Ions still cross both ways<br/>Concentrations remain unequal"]
```

**How many ions had to leave?** Very few. For a spherical cell 20 µm across with a typical membrane, building about 90 mV takes roughly 0.002% of the $\mathrm{K^+}$ inside. The concentrations are therefore practically unchanged, although the voltage has changed a lot.

#### The invariant: add two free-energy terms

Take one mole of ion X moving **into** the compartment.

$$
\Delta G_{\text{in}} = \underbrace{RT \ln\frac{[X]_{\text{in}}}{[X]_{\text{out}}}}_{\text{chemical term}} + \underbrace{zFV_m}_{\text{electrical term}}
$$

| Symbol | Meaning | Value used here |
| --- | --- | --- |
| $R$ | Gas constant | $0.008314$ kJ/(mol·K) |
| $T$ | Temperature in kelvin (°C + 273) | 310 K (body temperature, 37 °C) |
| $RT$ | Thermal energy scale per mole | about 2.58 kJ/mol |
| $\ln$ | Natural logarithm |  |
| $z$ | Charge number of the ion | $+1$ for $\mathrm{K^+}$, $\mathrm{Na^+}$; $-1$ for $\mathrm{Cl^-}$ |
| $F$ | Charge of one mole of single charges | 96.5 kJ per volt per mole |
| $V_m$ | Inside minus outside voltage | **in volts** in this equation |

The sum is the **electrochemical potential difference**. For movement outward, flip the sign: $\Delta G_{\text{out}} = -\Delta G_{\text{in}}$.

#### The balance point: the Nernst potential

The **Nernst potential** $E_X$ is the voltage at which the two terms cancel, so that $\Delta G_{\text{in}} = 0$. Setting the sum to zero and solving for voltage gives:

$$
E_X = \frac{RT}{zF}\ln\frac{[X]_{\text{out}}}{[X]_{\text{in}}} \approx \frac{61.5\ \text{mV}}{z}\log_{10}\frac{[X]_{\text{out}}}{[X]_{\text{in}}} \quad (37\,^\circ\text{C})
$$

The ratio is now *out over in* because moving the electrical term across the equals sign changes its sign, and that sign flips the logarithm's ratio.

For a singly charged ion, each tenfold concentration ratio is worth about **61.5 mV**, or equivalently **5.9 kJ/mol**.

#### The driving force

$$
\text{driving force} = V_m - E_X \qquad\text{and}\qquad \Delta G_{\text{in}} = zF\,(V_m - E_X)
$$

$E_X$ says where balance *would be*. $V_m$ says where the membrane *is*. The gap between them is what remains to push the ion.

| Ion type | $V_m - E_X$ negative | $V_m - E_X = 0$ | $V_m - E_X$ positive |
| --- | --- | --- | --- |
| Positive ($z > 0$) | Net movement **in** | No net movement | Net movement **out** |
| Negative ($z < 0$) | Net movement **out** | No net movement | Net movement **in** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" width="100%" role="img" aria-label="Voltage number line showing driving forces on potassium and sodium (svg_diagram)">  
<title>Driving force = Vm minus E (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="210" fill="`#ffffff`" />  
<line x1="30" y1="110" x2="610" y2="110" stroke="`#111827`" stroke-width="2" />  
<line x1="133" y1="38" x2="133" y2="170" stroke="`#111827`" stroke-width="1.5" stroke-dasharray="4 4" />  
<line x1="74" y1="68" x2="74" y2="118" stroke="`#b45309`" stroke-width="2" />  
<line x1="351" y1="103" x2="351" y2="117" stroke="`#111827`" stroke-width="2" />  
<line x1="542" y1="102" x2="542" y2="162" stroke="`#1d4ed8`" stroke-width="2" />  
<line x1="74" y1="76" x2="133" y2="76" stroke="`#b45309`" stroke-width="3" marker-end="url(#headK)" />  
<line x1="542" y1="154" x2="133" y2="154" stroke="`#1d4ed8`" stroke-width="3" marker-end="url(#headNa)" />  
<g font-family="sans-serif" font-size="13" fill="`#111827`">  
<text x="133" y="28" text-anchor="middle">Vm = −70 mV</text>  
<text x="145" y="70" fill="`#b45309`">K⁺: Vm − E = +19 mV</text>  
<text x="74" y="134" text-anchor="middle" fill="`#b45309`">E(K) = −89</text>  
<text x="351" y="134" text-anchor="middle">0 mV</text>  
<text x="542" y="95" text-anchor="middle" fill="`#1d4ed8`">E(Na) = +61.5</text>  
<text x="338" y="173" text-anchor="middle" fill="`#1d4ed8`">Na⁺: Vm − E = −131.5 mV</text>  
<text x="320" y="200" text-anchor="middle" font-size="12">Arrows show the signed value Vm − E, not the path an ion travels.</text>  
</g>  
</svg>

### Worked -> Faded Practice + Misconception Repair

#### Worked example: $\mathrm{K^+}$

**Given:** $[\mathrm{K^+}]_{\text{in}} = 140$ mM, $[\mathrm{K^+}]_{\text{out}} = 5$ mM, $V_m = -70$ mV, 37 °C, open $\mathrm{K^+}$ channel.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Chemical term, entering | $2.58 \times \ln(140/5) = +8.59$ kJ/mol | Entering means moving toward the crowded side, which costs energy |
| 2. Electrical term, entering | $(+1)(96.5)(-0.070) = -6.76$ kJ/mol | A positive ion entering a negative interior releases energy |
| 3. Add them | $\Delta G_{\text{in}} = +8.59 - 6.76 = +1.83$ kJ/mol | The two effects oppose, and the chemical one is larger |
| 4. Direction | $\Delta G_{\text{out}} = -1.83$ kJ/mol, so net flux is **outward** | The negative direction is the favored one |
| 5. Nernst potential | $E_K = 61.5 \times \log_{10}(5/140) = -89.0$ mV | This is the voltage that would cancel step 1 exactly |
| 6. Check by driving force | $-70 - (-89) = +19$ mV, and $96.5 \times 0.019 = 1.83$ kJ/mol | Positive ion with a positive gap moves out; both routes agree |

#### Faded example: $\mathrm{Na^+}$

> [!question] Complete steps 2 to 5  
> **Given:** $[\mathrm{Na^+}]_{\text{in}} = 14.5$ mM, $[\mathrm{Na^+}]_{\text{out}} = 145$ mM, $V_m = -70$ mV, 37 °C, open $\mathrm{Na^+}$ channel.
>
> 1. Chemical term, entering: $2.58 \times \ln(14.5/145) = -5.94$ kJ/mol. It is negative because entering moves toward the less crowded side.
> 2. Electrical term, entering: ______
> 3. $\Delta G_{\text{in}}$: ______
> 4. $E_{Na}$: ______
> 5. Driving force and direction: ______

> [!check]- Answer & Why  
> 2. $(+1)(96.5)(-0.070) = -6.76$ kJ/mol. The voltage and charge sign match the $\mathrm{K^+}$ case, so this term is identical.  
> 3. $-5.94 - 6.76 = -12.7$ kJ/mol. Both effects push inward, so they reinforce.  
> 4. $61.5 \times \log_{10}(145/14.5) = +61.5$ mV. The interior would have to be *positive* to hold $\mathrm{Na^+}$ back.  
> 5. $-70 - 61.5 = -131.5$ mV. For a positive ion, a negative value means **inward**. Check: $96.5 \times (-0.1315) = -12.7$ kJ/mol.

#### Misconception repair

**Misconception 1: "An open channel moves ions until both sides have equal concentrations."**

The channel permits net movement until $\Delta G = 0$, which includes the electrical term. At $V_m = -89$ mV, $\mathrm{K^+}$ is at equilibrium with a 28-fold concentration difference. Equal concentrations are the balance point only when $V_m = 0$.

**Misconception 2: "At the Nernst potential, ions stop crossing."**

Ions keep making random crossings. At $E_X$, the number going in per second equals the number going out. **Net** flux is zero; individual traffic is not. This is the same dynamic equilibrium you met for chemical reactions.

#### Where the model applies and where it breaks

- **One ion at a time.** Each ion species has its own Nernst potential. A membrane at $E_K$ is not thereby at equilibrium for $\mathrm{Na^+}$.
- **Direction, not speed.** A large driving force with no open path gives essentially no flux. The rate also depends on how many channels are open and how readily each passes ions.
- **Concentrations stand in for activities.** *Activity* means effective concentration, which is reduced by crowding among ions. The substitution is an approximation.
- **Temperature matters.** The factor is 61.5 mV at 37 °C but 59.2 mV at 25 °C. This is why it is often rounded to "about 60 mV".
- **Small compartments need care.** In a tiny vesicle, building a voltage can move a noticeable fraction of the ions, so you cannot assume the concentrations stayed fixed.

In the problems here, concentrations and voltage are given as measured or experimentally held values.

### Exit Check (Production & Transfer)

Answer each without looking back.

> [!question] 1. Explain the cause  
> A membrane passes only $\mathrm{K^+}$, with a 28-fold higher concentration inside and an initial voltage of 0 mV. Explain, step by step, why net efflux stops long before the concentrations become equal.

> [!check]- Answer & Why  
> Random motion first produces more outward than inward crossings. Each net departure moves positive charge out and leaves negative charge behind. The growing negative voltage pulls $\mathrm{K^+}$ inward. Net flux reaches zero when this electrical term exactly cancels the chemical term. Only a tiny fraction of the ions has to move to build that voltage in a typical cell, so the concentration difference remains.
>
> A complete answer needs all three links: **charge separates → voltage opposes → the two terms cancel**.

> [!question] 2. Predict a perturbation  
> An experimenter's electrodes hold $V_m$ at $-70$ mV. Outside $\mathrm{K^+}$ is raised from 5 to 20 mM, and inside stays at 140 mM. Find $E_K$, the driving force, $\Delta G_{\text{in}}$, and the direction through an open $\mathrm{K^+}$ channel.

> [!check]- Answer & Why
>
> - $E_K = 61.5 \times \log_{10}(20/140) = -52.0$ mV
> - Driving force $= -70 - (-52) = -18$ mV
> - $\Delta G_{\text{in}} = (+1)(96.5)(-0.018) = -1.74$ kJ/mol
> - Net movement is **inward**.
>
> Raising outside $\mathrm{K^+}$ shrinks the concentration difference, so its outward push can no longer overcome the voltage's inward pull. $\mathrm{K^+}$ enters even though it is still more concentrated inside.

> [!question] 3. Transfer to a negative ion  
> $\mathrm{Cl^-}$ is 10 mM inside and 110 mM outside. Which way does it move through an open $\mathrm{Cl^-}$ channel at $V_m = -70$ mV? At $V_m = -50$ mV?

> [!check]- Answer & Why  
> $E_{Cl} = \dfrac{61.5}{-1}\log_{10}(110/10) = -64.0$ mV
>
| $V_m$ | $V_m - E_{Cl}$ | $\Delta G_{\text{in}} = zF(V_m - E_{Cl})$ | Net $\mathrm{Cl^-}$ movement |
| --- | --- | --- | --- |
| $-70$ mV | $-6$ mV | $+0.58$ kJ/mol | **Out** |
| $-50$ mV | $+14$ mV | $-1.35$ kJ/mol | **In** |
>
> The charge is negative, so the direction rule is the reverse of the one for $\mathrm{K^+}$. The same open channel carries net flux either way, depending on which side of $E_{Cl}$ the voltage sits. At $-70$ mV, $\mathrm{Cl^-}$ leaves *against its concentration difference* because the negative interior repels it strongly enough. The total free-energy change is still downhill.

### Retention Anchors

**Core primitives**

- $\Delta G_{\text{in}} = RT\ln([X]_{\text{in}}/[X]_{\text{out}}) + zFV_m$
- $E_X \approx (61.5\ \text{mV}/z)\log_{10}([X]_{\text{out}}/[X]_{\text{in}})$ at 37 °C
- Driving force $= V_m - E_X$, and $\Delta G_{\text{in}} = zF(V_m - E_X)$

**Causal edges**

- Concentration difference → unequal random crossings → net flux
- Net charge movement → voltage → electrical push that opposes further separation
- Two terms cancel → $\Delta G = 0$ → zero net flux, with traffic both ways
- Change a concentration → $E_X$ shifts → the driving force can change size or sign
- Change $V_m$ → the driving force changes while $E_X$ stays put

**Boundary conditions**

- Nernst describes **one ion at equilibrium**.
- Driving force gives **direction**, not rate.
- A channel **permits** downhill movement; it cannot drive net movement uphill on the total electrochemical scale.
- "Down the gradient" means down the **combined** gradient, which can be up the concentration difference.
