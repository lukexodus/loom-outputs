## Chapter 8 Synthesis: Redox, Electrochemistry, and Whole-System Transfer

This chapter links one idea across nine units: **electrons moving between species can be counted, harnessed, predicted, and reversed, but the number only tells you direction and extent, never speed.** The sections below connect the units, separate the ideas that look alike, and give you mixed practice.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  A["Oxidation numbers: track who gains or loses electrons"] -->|"count electrons exactly"| B["Half-reactions: balance atoms, charge, electrons"]
  B -->|"separate the halves physically"| C["Galvanic cell: anode, cathode, wire, salt bridge"]
  C -->|"cathode height minus anode height"| D["Standard cell potential E°cell"]
  D -->|"ΔG° = -nFE° and ln K = nFE°/RT"| E["Direction and extent: ΔG° and K"]
  E -->|"concentrations change Q"| F["Nernst equation: E = E° - (RT/nF) ln Q"]
  F -->|"Q rises to K, E falls to 0"| G["Equilibrium: a dead cell"]
  E -->|"ΔG > 0 needs an outside push"| H["Electrolysis: Q = It, moles of e-, mass"]
  I["Acid-base: pH sets [H+]"] -->|"H+ appears in Q"| F
  F -->|"redox uses or makes H+, so pH moves"| I
  E -.->|"says nothing about speed"| J["Kinetics: rate law, Ea, catalyst, overpotential"]
  J -->|"high barriers can override the favored product"| H
  K["Habit: direction, then extent, then speed, then regime"] --> E
  K --> J
```

**How to read the map:** the solid arrows run from bookkeeping (oxidation numbers) to prediction (voltage, ΔG, K) to real conditions (Nernst, pH, electrolysis). The dotted arrow is the most important one in the chapter, because everything thermodynamic stops at the edge of kinetics.

### Side-by-Side Discrimination Table

| Pair | Use A when… | Use B when… | Typical failure mode |
| --- | --- | --- | --- |
| **Oxidation vs. reduction** | Oxidation number goes **up** (electrons lost) | Oxidation number goes **down** (electrons gained) | Thinking oxidation needs oxygen. Oxygen is often a bystander. |
| **Oxidizing agent vs. reducing agent** | You want the species that **takes** electrons (it is the one reduced) | You want the species that **supplies** electrons (it is the one oxidized) | Naming the species that changed instead of the one that caused the change. |
| **Galvanic vs. electrolytic cell** | The reaction is spontaneous and produces electricity (anode is **−**) | You force a non-spontaneous reaction with an outside voltage (anode is **+**) | Calling the anode "always positive." Oxidation is at the anode in *both*. |
| **$E^\circ$ vs. $E$** | All solutions are 1 M, gases at 1 bar, and the temperature is 25 °C | Concentrations differ or the cell has been running ($E = E^\circ - \frac{RT}{nF}\ln Q$) | Using $E^\circ$ for a diluted cell. Believing $E^\circ = 0$ means no voltage in a concentration cell. |
| **$E^\circ$, $\Delta G^\circ$, $K$** | You want **how far** it goes at equilibrium: $\ln K = nFE^\circ/RT$ | You want **maximum work**: $\Delta G^\circ = -nFE^\circ$ | Adding the electrons of the two half-reactions to get $n$. Count them once, from the balanced equation. |
| **$Q$ vs. $K$** | Describing the **present** mixture | Describing the **final** equilibrium mixture | Flipping $Q$ upside down. Including solids in $Q$. |
| **Thermodynamic vs. kinetic control** | The path can reverse, so the lowest-$G$ state wins | The path cannot reverse, so the lowest barrier wins | Reading "large positive $E$" as "fast." |
| **Acidic vs. basic balancing** | Fix O with $H_2O$ and H with $H^+$ | Do the acidic steps, then add equal $OH^-$ to **both** sides | Adding $OH^-$ to one side only. Checking atoms but not charge. |

### Interleaved Practice Set

Try each problem on your own before opening the answer. The problems deliberately switch units, so ask yourself first: *what is this problem really asking: direction, extent, speed, or amount?*

> [!question] Problem 1: A running Zn–Cu cell  
> A cell is built at 25 °C: Zn(s) | Zn²⁺ (0.010 M) || Cu²⁺ (1.0 M) | Cu(s).  
> Standard reduction potentials: Cu²⁺/Cu = +0.34 V; Zn²⁺/Zn = −0.76 V.
>
> **(a)** Which electrode is the anode, and which way do electrons flow in the wire?  
> **(b)** Find $E^\circ_{\text{cell}}$, $\Delta G^\circ$ (in kJ per mole of reaction), and $K$.  
> **(c)** Find the actual voltage $E$ for the concentrations given.  
> **(d)** A classmate says: "1.1 V is a big voltage, so the zinc will dissolve very quickly." Respond.
>
> > [!check]- Answer & Why
> >
> > **(a)** Zn has the lower reduction potential, so it is oxidized: **Zn is the anode** (negative), and **Cu is the cathode**. Electrons flow through the wire from Zn to Cu. Ions (not electrons) move through the salt bridge.
> >
> > **(b)** Overall: Zn + Cu²⁺ → Zn²⁺ + Cu, so $n = 2$.  
> > $E^\circ_{\text{cell}} = E^\circ_{\text{cathode}} - E^\circ_{\text{anode}} = 0.34 - (-0.76) = +1.10$ V.  
> > $\Delta G^\circ = -nFE^\circ = -(2)(96{,}485)(1.10) \approx -2.12\times10^5$ J $\approx$ **−212 kJ**.  
> > $\log_{10}K = \dfrac{nE^\circ}{0.0592} = \dfrac{2(1.10)}{0.0592} \approx 37.2$, so $K \approx 10^{37}$.  
> > Positive $E^\circ$ gives negative $\Delta G^\circ$ and $K \gg 1$. All three say "favored and goes nearly to completion."
> >
> > **(c)** $Q = \dfrac{[\text{Zn}^{2+}]}{[\text{Cu}^{2+}]} = \dfrac{0.010}{1.0} = 0.010$ (solids are left out).  
> > $E = E^\circ - \dfrac{0.0592}{2}\log Q = 1.10 - 0.0296(-2) = 1.10 + 0.059 \approx$ **1.16 V**.  
> > $Q < 1$ means the mixture is "far from equilibrium," so the voltage is *above* $E^\circ$. Check: $Q < K$ and $E > 0$, as expected.
> >
> > **(d)** Voltage and $K$ describe **direction and extent**, not speed. How fast Zn dissolves depends on the rate, which is set by activation energy, surface area, and concentration. A large $E$ gives no automatic speed (the aluminum–water reaction is favored but very slow). The current you actually draw is also limited by the cell's resistance.

> [!question] Problem 2: Balancing, counting, and an acidity twist  
> Permanganate oxidizes iron(II) in acid: MnO₄⁻ + Fe²⁺ → Mn²⁺ + Fe³⁺.
>
> **(a)** Give the oxidation number of Mn before and after. Which species is the oxidizing agent?  
> **(b)** Balance the equation in acidic solution using half-reactions.  
> **(c)** A 20.0 mL portion of 0.0200 M MnO₄⁻ exactly reacts with an Fe²⁺ sample. What mass of Fe²⁺ was in the sample? (Fe = 55.85 g/mol)  
> **(d)** Given $E^\circ(\text{MnO}_4^-/\text{Mn}^{2+}) = +1.51$ V and $E^\circ(\text{Fe}^{3+}/\text{Fe}^{2+}) = +0.77$ V, how much does the permanganate half-reaction's $E$ change if the solution goes from pH 0 to pH 3 (all else at 1 M)?
>
> > [!check]- Answer & Why
> >
> > **(a)** Mn goes from **+7** (in MnO₄⁻) to **+2** (in Mn²⁺), so it gains 5 electrons and is reduced. **MnO₄⁻ is the oxidizing agent.** Fe goes from +2 to +3 and is oxidized, so Fe²⁺ is the reducing agent.
> >
> > **(b)** Follow "split, fix atoms, fix O, fix H, fix charge, match electrons, add, verify."  
> > Reduction: MnO₄⁻ + 8H⁺ + 5e⁻ → Mn²⁺ + 4H₂O  
> > Oxidation: Fe²⁺ → Fe³⁺ + e⁻ (multiply **every** term by 5)  
> > Overall: **MnO₄⁻ + 8H⁺ + 5Fe²⁺ → Mn²⁺ + 4H₂O + 5Fe³⁺**  
> > Verify: atoms match on both sides. Charge is 1(−1) + 8(+1) + 5(+2) = +17 on the left, and (+2) + 5(+3) = +17 on the right. No electrons remain.
> >
> > **(c)** Moles MnO₄⁻ = (0.0200 L)(0.0200 M) = 4.00 × 10⁻⁴ mol. The ratio is 1 MnO₄⁻ : 5 Fe²⁺, so moles Fe²⁺ = 5(4.00 × 10⁻⁴) = 2.00 × 10⁻³ mol. Mass = (2.00 × 10⁻³)(55.85) ≈ **0.112 g**.
> >
> > **(d)** $Q = \dfrac{1}{[\text{H}^+]^8}$ for this half-reaction (other species at 1 M), with $n = 5$.  
> > $E = 1.51 - \dfrac{0.0592}{5}\log\dfrac{1}{[\text{H}^+]^8} = 1.51 - \dfrac{0.0592}{5}(8\,\text{pH}) = 1.51 - 0.0947\,\text{pH}$.  
> > At pH 3, $E \approx 1.51 - 0.28 \approx 1.23$ V, a drop of about **0.28 V**. The reaction is still favored ($1.23 > 0.77$), but the oxidizing power is clearly weaker in less acidic solution. Acid–base conditions feed straight into $Q$.  
> > *Caution:* at much higher pH, permanganate can form a solid (MnO₂) instead, which means a new half-reaction and a new calculation.

> [!question] Problem 3: Electrolysis of copper(II) sulfate  
> A current of 2.00 A passes through aqueous CuSO₄ for 965 s using inert (platinum) electrodes. (Cu = 63.55 g/mol)
>
> **(a)** At which electrode does copper form, and what is its sign?  
> **(b)** What mass of copper is deposited (assume 100% efficiency)?  
> **(c)** The anode candidates are water and sulfate. Water is oxidized: 2H₂O → O₂ + 4H⁺ + 4e⁻. How many moles of O₂ form, and what happens to the pH near the anode?  
> **(d)** Why does this process need a power supply, and what would change if the anode were made of copper instead of platinum?
>
> > [!check]- Answer & Why
> >
> > **(a)** Copper ions are *reduced* (Cu²⁺ + 2e⁻ → Cu), and reduction is always at the cathode. In electrolysis the cathode is **negative**, because the power supply pushes electrons onto it.
> >
> > **(b)** Charge: $Q_e = It = (2.00)(965) = 1930$ C.  
> > Moles of electrons $= 1930/96{,}485 = 0.0200$ mol.  
> > Two electrons per Cu: moles Cu $= 0.0100$ mol, so mass $= 0.0100 \times 63.55 \approx$ **0.636 g**.  
> > (If the same charge went through Ag⁺ instead, it would make 0.0200 mol, about 2.16 g. One electron per particle gives more moles. That is the "more electrons per particle, fewer moles" rule.)
> >
> > **(c)** The same 0.0200 mol of electrons passes at the anode (electrons conserved). Moles O₂ $= 0.0200/4 = $ **0.00500 mol**. The oxygen goes from −2 in H₂O to 0 in O₂, so it is oxidized. Sulfate's sulfur is already at its highest common oxidation number (+6), so water wins. The reaction **makes H⁺**, so the solution near the anode becomes **more acidic** (pH falls).
> >
> > **(d)** The overall reaction is not spontaneous ($\Delta G > 0$), so an outside voltage larger than the reverse cell's voltage must be applied. With a copper anode, copper metal itself becomes a candidate and is usually easier to oxidize than water, so the anode would dissolve (Cu → Cu²⁺ + 2e⁻) instead of making O₂. This is why the electrode itself must always be on your candidate list. Note also that real products can be decided partly by overpotential (a kinetic barrier), so $E^\circ$ values alone can mislead in close contests.

> [!question] Problem 4: The concentration cell that "dies"  
> A cell has two silver electrodes: Ag | Ag⁺ (0.010 M) || Ag⁺ (1.0 M) | Ag at 25 °C.
>
> **(a)** Which side is the cathode, and why, given that $E^\circ = 0$?  
> **(b)** Calculate the initial voltage.  
> **(c)** After the cell runs for a long time, the voltmeter reads 0 V. A friend says "the electrons ran out." Correct this, and state the values of $Q$ and $K$.  
> **(d)** Is a cell with $E = 0$ the same as a cell where *nothing can happen at all*? Explain what else could cause "no current."
>
> > [!check]- Answer & Why
> >
> > **(a)** Same metal and same ion on both sides, so $E^\circ_{\text{cell}} = 0$. The voltage comes entirely from concentration. The reaction runs to even out the concentrations, so Ag⁺ is *used up* (reduced) on the **1.0 M side, which is the cathode**. The 0.010 M side is the anode, where Ag is oxidized to make more Ag⁺.
> >
> > **(b)** The net reaction is Ag⁺(1.0 M) → Ag⁺(0.010 M), with $n = 1$. $Q = \dfrac{0.010}{1.0} = 0.010$.  
> > $E = 0 - 0.0592\log(0.010) = 0 - 0.0592(-2) \approx$ **+0.118 V**.  
> > ($E^\circ = 0$ does *not* mean zero voltage. It only means the standard-state part contributes nothing.)
> >
> > **(c)** The cell stopped because the two concentrations became equal, so $Q$ rose from 0.010 up to 1. For this cell $K = 1$ (since $E^\circ = 0$, $\ln K = 0$). Therefore $Q = K = 1$ and $E = 0$: **equilibrium**, not "electrons ran out." The metal and solutions are still there. There is just no remaining driving force.
> >
> > **(d)** No. $E = 0$ at equilibrium means no *net* driving force. But a cell can also show no current while still having a large $E$: if the salt bridge is removed (no ionic path, charge builds up and opposes the flow), or if the reaction is kinetically blocked. "No current" therefore does not by itself mean equilibrium.

### Novel Transfer Challenge

> [!question] A voltage-based acid meter  
> A lab builds a pH-measuring cell with no glass electrode. One half-cell is a platinum electrode in the unknown solution with H₂ gas bubbled over it at 1 bar. The other half-cell is the standard hydrogen electrode (SHE), with 1 M H⁺ and H₂ at 1 bar. A salt bridge joins them. The temperature is 25 °C.
>
> The unknown solution is 0.100 M of a weak acid HA, which only partly ionizes: HA ⇌ H⁺ + A⁻. The voltmeter reads **0.1776 V**, with the SHE as the cathode (positive terminal).
>
> **(a)** Write the net cell reaction and explain why $E^\circ_{\text{cell}} = 0$ yet the cell still gives a voltage.  
> **(b)** Show that $E_{\text{cell}} = 0.0592 \times \text{pH}$, and find the pH of the unknown solution.  
> **(c)** Find $K_a$ of the acid.  
> **(d)** Find $\Delta G^\circ$ for the ionization of HA. Does a positive $\Delta G^\circ$ mean "no ionization"?  
> **(e)** Use the habit *direction, extent, speed, regime*: which of your conclusions are solid, and which are shaky? What data would settle the shaky ones?
>
> > [!check]- Answer & Why
> >
> > **(a)** At the unknown side (anode, oxidation): H₂ → 2H⁺(unknown) + 2e⁻. At the SHE (cathode, reduction): 2H⁺(1 M) + 2e⁻ → H₂.  
> > Net: **H₂ + 2H⁺(1 M) → 2H⁺(unknown) + H₂**, so $n = 2$. Both half-cells are the same half-reaction, so $E^\circ_{\text{cell}} = 0 - 0 = 0$. The voltage comes entirely from $\ln Q$, exactly like a concentration cell.
> >
> > **(b)** $Q = \dfrac{[\text{H}^+_{\text{unknown}}]^2}{[\text{H}^+_{\text{SHE}}]^2} = [\text{H}^+]^2$ (gases at 1 bar cancel).  
> > $E = 0 - \dfrac{0.0592}{2}\log[\text{H}^+]^2 = -0.0592\log[\text{H}^+] = 0.0592\,\text{pH}$.  
> > (Doubling the equation changes $n$ and the exponent together, so $E$ is unchanged.)  
> > pH $= 0.1776/0.0592 =$ **3.00**, so $[\text{H}^+] = 1.0\times10^{-3}$ M.
> >
> > **(c)** From HA ⇌ H⁺ + A⁻: $[\text{H}^+] = [\text{A}^-] = 1.0\times10^{-3}$ M and $[\text{HA}] = 0.100 - 0.001 = 0.099$ M.  
> > $K_a = \dfrac{(1.0\times10^{-3})^2}{0.099} \approx$ **1.0 × 10⁻⁵**.
> >
> > **(d)** $\Delta G^\circ = -RT\ln K = -(8.314)(298)\ln(1.0\times10^{-5}) \approx +2.85\times10^{4}$ J $\approx$ **+28.5 kJ/mol**.  
> > Positive $\Delta G^\circ$ means $K < 1$, so the equilibrium *favors reactants* but does **not** forbid ionization. Here about 1% of the acid ionizes, and a small $K$ means a small extent, not "no reaction at all."
> >
> > **(e)**
> >
> > - **Direction:** reliable. $E > 0$ shows the cell reaction runs as written, and the acid does ionize to a small degree.
> > - **Extent:** reasonably reliable at this concentration, but $K_a$ rests on three assumptions. First, concentrations stand in for activities, which is weaker in concentrated solutions. Second, 0.0592 V applies only at 25 °C. Third, H⁺ comes only from HA and not from water (fine at pH 3).
> > - **Speed:** not addressed at all. Neither $E$ nor $K_a$ says how quickly the electrode responds, how fast ionization reaches equilibrium, or how stable the reading is. Response time would need a measurement over time.
> > - **Regime:** requires H₂ at truly 1 bar, a clean platinum surface (a kinetic and catalytic issue, since a poisoned electrode reads wrong), and a good salt bridge. Repeating the measurement at two or more concentrations of HA, and checking that the reading is stable, would test these assumptions.
