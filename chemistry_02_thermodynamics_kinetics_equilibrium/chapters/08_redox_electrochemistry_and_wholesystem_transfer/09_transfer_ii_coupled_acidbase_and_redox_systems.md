## Transfer II: Coupled Acid–Base and Redox Systems

### Advance Organizer

**Where you are.** This is the last unit. You already have acid–base tools and redox tools, and here you use both on the same beaker.

**The problem.** A real water solution does not announce which chapter it belongs to. An iron nail in slightly acidic water involves proton transfer, electron transfer and reaction speed at the same time.

| Earlier idea | One-sentence refresher | Job today |
| --- | --- | --- |
| pH of solutions | pH $= -\log_{10}[\text{H}^+]$, where H⁺ is shorthand for H₃O⁺. | Supplies a number to the redox calculation |
| Buffers | A weak acid and its conjugate base resist pH change until one is used up. | Holds pH steady while metal dissolves |
| Nernst equation | Actual concentrations shift a voltage away from its standard value. | Lets pH change the voltage |
| Kinetic vs. thermodynamic control | The lowest energy barrier governs speed, and the lowest $G$ governs the final state. | Separates "can it go?" from "how fast?" |
| Transfer I | Ask direction, then extent, then speed. | The order of attack |
| Electrolysis | An outside voltage can force a nonspontaneous reaction. | Contrast: today nothing is forced |
| Titration curves | Do the stoichiometry first, then find the equilibrium pH. | Updates pH after acid is consumed |

All standard potentials below are textbook values at 25 °C, written as **reductions** (gain of electrons).

> [!question] Entry Prediction  
> Iron sits in water open to air. The two half-reactions are:
>
> - Fe²⁺ + 2e⁻ → Fe
> - O₂ + 4H⁺ + 4e⁻ → 2H₂O
>
> You raise the pH from 4 to 6, and dissolved Fe²⁺ stays unchanged. Commit to answers: (1) Which half-reaction's potential changes? (2) Does the cell voltage rise or fall? (3) Does the voltage tell you how fast the iron corrodes?

> [!check]- Answer & Why
>
> 1. Only the oxygen half-reaction changes, because only it contains H⁺.
> 2. The voltage **falls**, by about 0.12 V. Raising the pH removes a reactant (H⁺), so the reduction has less tendency to happen.
> 3. No. Voltage measures the energy available per unit of charge. Speed depends on energy barriers and on how quickly reactants reach the metal.

### Concrete-to-Abstract Model

#### Grounded case: a wet nail

**Corrosion** means a metal being oxidized by its surroundings. On a wet nail, one spot gives up iron atoms as ions while another spot hands the released electrons to O₂. It is a battery with its two ends connected through the metal itself.

**Figure 1: Corrosion as a short-circuited cell (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 220" width="100%" font-family="sans-serif" font-size="12">  
<title>Corrosion cell on an iron surface (svg_diagram)</title>  
<rect x="20" y="15" width="480" height="115" rx="30" fill="`#2b7bb9`" fill-opacity="0.12" stroke="`#2b7bb9`" />  
<rect x="20" y="130" width="480" height="75" fill="`#888888`" fill-opacity="0.25" stroke="currentColor" />  
<circle cx="130" cy="130" r="7" fill="`#d9822b`" />  
<circle cx="390" cy="130" r="7" fill="`#2b7bb9`" />  
<text x="260" y="35" text-anchor="middle" fill="currentColor">Water carries ions (acts as the salt bridge)</text>  
<line x1="130" y1="120" x2="130" y2="75" stroke="currentColor" marker-end="url(#ar1)" />  
<text x="130" y="65" text-anchor="middle" fill="currentColor">Fe²⁺ leaves</text>  
<line x1="390" y1="75" x2="390" y2="120" stroke="currentColor" marker-end="url(#ar1)" />  
<text x="390" y="65" text-anchor="middle" fill="currentColor">O₂ and H⁺ arrive</text>  
<line x1="205" y1="100" x2="315" y2="100" stroke="currentColor" stroke-dasharray="4 3" marker-end="url(#ar1)" />  
<text x="260" y="93" text-anchor="middle" fill="currentColor">positive ions drift</text>  
<line x1="155" y1="155" x2="365" y2="155" stroke="currentColor" stroke-width="2" marker-end="url(#ar1)" />  
<text x="260" y="173" text-anchor="middle" fill="currentColor">e⁻ travel through metal (the wire)</text>  
<text x="130" y="195" text-anchor="middle" fill="currentColor">ANODE: Fe → Fe²⁺ + 2e⁻</text>  
<text x="390" y="195" text-anchor="middle" fill="currentColor">CATHODE: O₂ is reduced</text>  
</svg>

#### New idea 1: pH enters Q and shifts the potential

At 25 °C the Nernst equation can be written with base-10 logs:

$$
E = E^\circ - \frac{0.0592\ \text{V}}{n}\log_{10} Q
$$

Here $n$ is the number of electrons and $Q$ is the reaction quotient. If H⁺ is a reactant, it sits in the bottom of $Q$. Take 2H⁺ + 2e⁻ → H₂ with hydrogen gas at 1 bar:

$$
E = 0 - \frac{0.0592}{2}\log_{10}\frac{1}{[\text{H}^+]^2} = -0.0592 \times \text{pH}
$$

Each pH unit lowers this potential by 0.0592 V. In general, for a reduction using $m$ H⁺ and $n$ electrons, the shift is $-0.0592 \times m/n$ volts per pH unit. No H⁺ (or OH⁻) in the half-reaction means no direct pH effect.

**Figure 2: Potential against pH (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" width="100%" font-family="sans-serif" font-size="12">  
<title>Half-reaction potentials versus pH (svg_diagram)</title>  
<line x1="70" y1="30" x2="70" y2="270" stroke="currentColor" />  
<line x1="70" y1="270" x2="490" y2="270" stroke="currentColor" />  
<line x1="70" y1="170" x2="490" y2="170" stroke="currentColor" stroke-opacity="0.25" />  
<g fill="currentColor" text-anchor="end"><text x="62" y="54">+1.2</text><text x="62" y="94">+0.8</text><text x="62" y="134">+0.4</text><text x="62" y="174">0.0</text><text x="62" y="214">−0.4</text><text x="62" y="254">−0.8</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="287">0</text><text x="130" y="287">2</text><text x="190" y="287">4</text><text x="250" y="287">6</text><text x="310" y="287">8</text><text x="370" y="287">10</text><text x="430" y="287">12</text><text x="490" y="287">14</text><text x="280" y="305">pH</text></g>  
<text x="20" y="20" fill="currentColor">E (volts)</text>  
<line x1="70" y1="48" x2="490" y2="131" stroke="`#2b7bb9`" stroke-width="2.5" />  
<text x="360" y="92" fill="currentColor">O₂ → H₂O</text>  
<line x1="70" y1="170" x2="490" y2="253" stroke="`#d9822b`" stroke-width="2.5" />  
<text x="250" y="190" fill="currentColor">H⁺ → H₂</text>  
<line x1="70" y1="232" x2="340" y2="232" stroke="currentColor" stroke-width="2.5" />  
<line x1="340" y1="232" x2="490" y2="232" stroke="currentColor" stroke-dasharray="6 4" />  
<text x="78" y="250" fill="currentColor">Fe²⁺ → Fe (10⁻⁶ M)</text>  
<text x="350" y="212" fill="currentColor">dashed: iron solids form</text>  
<line x1="196" y1="231" x2="196" y2="75" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="214" y1="231" x2="214" y2="199" stroke="currentColor" stroke-width="2" />  
<text x="150" y="130" fill="currentColor">1.57 V</text>  
<text x="220" y="224" fill="currentColor">0.35 V</text>  
<text x="204" y="55" text-anchor="middle" fill="currentColor">pH 4.46</text>  
</svg>

**How to read it:** the vertical gap from the iron line up to an oxidant's line is $E_\text{cell}$. The oxygen and hydrogen lines slope. The iron line stays flat while Fe²⁺ remains dissolved.

#### New idea 2: order simultaneous equilibria by dominance

When several equilibria share one solution, do not solve them all at once. Settle the one that controls the most material first, pass its result to the smaller ones, then check that the smaller ones did not disturb it.

| Order | Question | Tool |
| --- | --- | --- |
| 1 | What sets the pH? Usually fast proton transfer among plentiful species. | Strong acid/base, weak equilibrium or buffer |
| 2 | What is each half-reaction's actual $E$ at that pH? | Nernst |
| 3 | Which way does each pairing go? | $E_\text{cell} = E_\text{cathode} - E_\text{anode}$, $\Delta G = -nFE$ |
| 4 | How far? Does the redox change the pH? | Stoichiometry, then recompute |
| 5 | How fast? | Separate kinetic evidence |

**Invariant:** acid–base chemistry and redox are linked through any species that appears in both, here H⁺.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: iron in an aerated acetate buffer

**Given.** 1.00 L of water holds 0.300 mol acetic acid (HA, pKa 4.76) to which 0.100 mol NaOH has been added. Iron is immersed. Air supplies O₂ at 0.21 bar. Take [Fe²⁺] = 1.0 × 10⁻⁶ M.

**Step 1: set the pH.** NaOH converts acid to conjugate base first, leaving 0.200 mol HA and 0.100 mol A⁻.

$$
\text{pH} = 4.76 + \log_{10}\frac{0.100}{0.200} = 4.46
$$

*Why first:* these species are plentiful and exchange protons quickly, so they dictate [H⁺].

**Step 2: find each actual potential.**

| Reduction | Calculation | $E$ |
| --- | --- | --- |
| Fe²⁺ → Fe | $-0.44 - \frac{0.0592}{2}\log\frac{1}{10^{-6}}$ | −0.62 V |
| H⁺ → H₂ (1 bar) | $-0.0592(4.46)$ | −0.26 V |
| O₂ → H₂O | $1.23 + \frac{0.0592}{4}\log 0.21 - 0.0592(4.46)$ | +0.96 V |

*Why:* standard values assume 1 M ions and pH 0, which is not this beaker.

**Step 3: decide direction.** Iron has the lowest reduction potential, so it runs backwards as the anode.

| Overall reaction | $E_\text{cell}$ | $\Delta G$ per mole Fe |
| --- | --- | --- |
| 2Fe + O₂ + 4H⁺ → 2Fe²⁺ + 2H₂O | +1.57 V | −304 kJ |
| Fe + 2H⁺ → Fe²⁺ + H₂ | +0.35 V | −68 kJ |

Both are favorable, and oxygen has the larger driving force.

**Step 4: check extent and the buffer.** Making 10⁻⁶ M Fe²⁺ uses only 2 × 10⁻⁶ mol of H⁺, so the pH holds. If 0.050 mol of Fe dissolved through the H₂ route, it would use 0.100 mol of acid:

Fe + 2HA → Fe²⁺ + 2A⁻ + H₂

That leaves 0.100 mol HA and 0.200 mol A⁻, so the pH rises to 5.06. *Why it matters:* a buffer has finite capacity, and [Fe²⁺] has also changed, so every potential must then be recomputed.

**Step 5: disturb it.** Add 0.050 mol NaOH to the *original* buffer. Now HA = A⁻ = 0.150 mol and pH = 4.76. Both cell voltages drop by about 0.018 V. The direction does not change.

**Step 6: ask about speed separately.** Nothing above gives a rate. Air-saturated water holds only about 0.25 millimoles of O₂ per litre, so oxygen has to travel to the metal. **[Inference]** In a sufficiently acidic, still solution, H₂ formation could consume more iron per second than the oxygen route despite its smaller voltage. Only a rate measurement can settle this.

*Model limits:* this treats Fe²⁺ as the only iron product and ignores acetate binding to it. In real aerated water, O₂ goes on to oxidize Fe²⁺, eventually giving rust.

#### Faded example: can pH choose which ion gets oxidized?

A buffer holds the pH at **3.00**. The solution contains 1.0 M Br⁻, 1.0 M Cl⁻, and equal concentrations of MnO₄⁻ (permanganate) and Mn²⁺.

| Reduction | $E^\circ$ |
| --- | --- |
| MnO₄⁻ + 8H⁺ + 5e⁻ → Mn²⁺ + 4H₂O | +1.51 V |
| Cl₂ + 2e⁻ → 2Cl⁻ | +1.36 V |
| Br₂ + 2e⁻ → 2Br⁻ | +1.07 V |

**Done for you:** the buffer sets the pH. Only the manganese half-reaction contains H⁺, so only its potential needs a pH correction. Assume Mn²⁺ is the product.

> [!question] Your steps  
> (a) Find $E$ for the permanganate reduction at pH 3.00. (b) Which halide can it oxidize? (c) Find $\Delta G$ for the favorable reaction, using 10 electrons.

> [!check]- Answer & Why  
> (a) $E = 1.51 - \frac{0.0592}{5}\times 8 \times 3.00 = 1.23$ V. Eight H⁺ per five electrons makes this potential very sensitive to pH.
>
> (b) Against Cl⁻: $1.23 - 1.36 = -0.13$ V, so it is not favorable. Against Br⁻: $1.23 - 1.07 = +0.16$ V, so it is favorable. Only bromide can be oxidized under these conditions.
>
> (c) $\Delta G = -nFE = -(10)(96485)(0.156) \approx -151$ kJ per mole of reaction: 2MnO₄⁻ + 10Br⁻ + 16H⁺ → 2Mn²⁺ + 5Br₂ + 8H₂O.
>
> This says nothing about speed. Also, near neutral pH permanganate commonly forms solid MnO₂ instead, which needs a different half-reaction.

#### Misconception 1: "pH has no effect on redox direction"

In the system above, compare chloride at two pH values:

| pH | $E$(permanganate) | $E_\text{cell}$ with Cl⁻ | Favored direction |
| --- | --- | --- | --- |
| 0 | 1.51 V | +0.15 V | Cl⁻ is oxidized |
| 3 | 1.23 V | −0.13 V | Reverse |

The sign flips. H⁺ is a reactant, so changing [H⁺] changes $Q$. $E^\circ$ itself stays fixed.

**Boundary:** pH need not change a cell voltage. If H⁺ effects in the two half-reactions are equal, they cancel.

#### Misconception 2: "A favorable cell potential guarantees rapid corrosion"

Aluminium has $E^\circ = -1.66$ V, a far stronger tendency to oxidize than iron. Yet aluminium window frames survive for years, because a thin, tightly attached oxide film blocks reactants from the metal. The metal is **metastable**: a lower-$G$ state exists, but the path to it is obstructed.

|  | Thermodynamic question | Kinetic question |
| --- | --- | --- |
| Asks | Which way, and how far? | How fast, and by which path? |
| Evidence | $E$, $\Delta G$, $K$ | Rate data, barriers, surface, transport |
| A catalyst | Changes nothing here | Can change the speed |

A related trap: equilibrium means $E_\text{cell} = 0$, not equal concentrations and not $E^\circ_\text{cell} = 0$. $Q$ changes until it equals $K$, while forward and reverse reactions continue at equal rates.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A hydrogen–oxygen fuel cell (2H₂ + O₂ → 2H₂O) is moved from a pH 0 electrolyte to a pH 14 electrolyte, with gas pressures unchanged. Both electrode potentials shift. What happens to the cell voltage, and why?

> [!check]- Answer & Why  
> It is unchanged, at 1.23 V for standard gas pressures. Each half-reaction uses one H⁺ per electron, so both potentials fall by $0.0592 \times 14 = 0.83$ V. The voltage is their **difference**, so the shifts cancel. Equivalently, H⁺ does not appear in the overall reaction or its $Q$. At pH 14 you may write the half-reactions with OH⁻, but the overall reaction is the same.

> [!question] 2. Unseen system: a copper pipe  
> Water buffered at pH 4.00 sits in a copper pipe. Take [Cu²⁺] = 1.0 × 10⁻⁶ M, and $E^\circ$(Cu²⁺/Cu) = +0.34 V.
>
> (a) Can H⁺ corrode the copper, forming H₂ at 1 bar?  
> (b) Can O₂ from air (0.21 bar) corrode it? Give $E_\text{cell}$.  
> (c) Predict the effect of raising the pH to 6.00, and separately of removing all O₂.  
> (d) A colleague says, "The voltage is large, so the pipe will fail within a month." Respond.

> [!check]- Answer & Why  
> First find copper's potential: $E = 0.34 - 0.0296 \times 6 = 0.16$ V.
>
> (a) $E(\text{H}^+) = -0.24$ V, so $E_\text{cell} = -0.24 - 0.16 = -0.40$ V. No. H⁺ is too weak an oxidant for copper under these conditions.
>
> (b) $E(\text{O}_2) = 1.23 - 0.01 - 0.24 = 0.98$ V, so $E_\text{cell} = +0.82$ V. Yes: 2Cu + O₂ + 4H⁺ → 2Cu²⁺ + 2H₂O.
>
> (c) At pH 6, $E(\text{O}_2) = 0.86$ V and $E_\text{cell} = 0.70$ V: still favorable, with less driving force. Without O₂, only the H⁺ route remains, and it is unfavorable, so no appreciable corrosion is expected. This assumes no other oxidant and nothing that binds copper ions.
>
> (d) The claim does not follow. Voltage gives no rate. Surface films, O₂ supply and reaction barriers control speed. Measuring metal mass loss or dissolved copper over time would test it.

### Retention Anchors

**Core primitives**

- A potential belongs to a half-reaction **under stated conditions**.
- $E = E^\circ - (0.0592/n)\log Q$ at 25 °C.
- $E_\text{cell} = E_\text{cathode} - E_\text{anode}$, and $\Delta G = -nFE_\text{cell}$.

**Causal edges**

- Acid–base system → sets pH → changes $Q$ → shifts $E$ → can reverse direction.
- Redox consumes or releases H⁺ → may exhaust a buffer → pH moves → recompute.
- Larger positive $E_\text{cell}$ → more negative $\Delta G$ per electron, with **no** automatic increase in rate.

**Boundary conditions**

- The factor 0.0592 V applies at 25 °C.
- Using concentrations in $Q$ is an approximation that weakens in concentrated solutions.
- If a new solid or product forms, write a new half-reaction.
- Equilibrium potentials cannot predict corrosion rates or reaction rates.

**The whole course in one line:** identify the species, find the direction, find the extent, then ask separately about speed.
