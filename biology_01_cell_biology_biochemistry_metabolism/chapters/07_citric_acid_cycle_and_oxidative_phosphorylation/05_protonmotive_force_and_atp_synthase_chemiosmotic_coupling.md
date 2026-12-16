## Proton-Motive Force and ATP Synthase: Chemiosmotic Coupling

### Advance Organizer

**Where you are.** The electron transport chain (ETC) passes electrons downhill to O₂. This unit shows how that downhill fall ends up as ATP.

**Three refreshers:**

- **Electron transport chain:** Complexes I, III and IV use redox free energy to pump H⁺ out of the matrix (the innermost compartment of the mitochondrion) into the intermembrane space (IMS, the gap between its two membranes).
- **Proton-motive force (Δp):** a proton gradient stores energy as both a voltage and a pH difference, and that energy can drive other work, such as secondary active transport.
- **ATP:** the cell holds ATP far above its equilibrium level, so *making* it is strongly uphill, about +50 kJ/mol or more.

**The problem.** The pumping complexes never touch the ADP that becomes ATP. So how does energy get from one to the other?

**Three new words.** *Chemiosmotic* means chemistry driven by movement across a membrane. *Coupling* means a downhill process pays for an uphill one. *Stoichiometry* means the fixed counting ratio, here the number of H⁺ per ATP.

> [!question] Entry Prediction  
> You build a sealed, microscopic lipid bubble (a **vesicle**). Its membrane holds only two proteins: **ATP synthase** (the ATP-making protein) and a light-driven proton pump taken from a salt-loving microbe. It has no electron transport chain, no NADH and no O₂ consumption. ADP and phosphate (Pᵢ) are supplied, and you switch on a light.
>
> Is ATP made? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Yes.** ATP synthase does not need the electron transport chain. It needs protons pushing across a sealed membrane, and *any* pump that creates that push will do. Racker and Stoeckenius showed this in 1974 using this kind of vesicle.
>
> If you answered "no, there is no fuel to oxidize", hold on to that reason. This unit replaces it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

Take the vesicle and change one thing at a time.

| Setup | H⁺ gradient? | ATP made? | What it tells you |
| --- | --- | --- | --- |
| Pump + synthase, sealed, light on | Yes | **Yes** | A gradient is enough |
| Same, in the dark | No | No | Something must build the gradient |
| Pump only, light on | Yes | No | A gradient alone makes no ATP |
| Both proteins, membrane full of holes | No (H⁺ flows straight back) | No | The membrane must be sealed |

So there are **two separate machines**. One builds the gradient and the other spends it. They never need to touch.

#### Step 2: The picture

The mitochondrion has the same design, with the ETC as the pump.

```mermaid
flowchart LR
    A["Electrons from NADH and FADH2"] --> B["ETC pumps H+ out of matrix"]
    B --> C["Delta p across sealed inner membrane"]
    C --> D["H+ returns through ATP synthase"]
    D --> E["Rotor turns"]
    E --> F["Catalytic sites change shape"]
    F --> G["ATP released"]
    C -. "leak" .-> H["H+ returns elsewhere: heat, no ATP"]
```

The only link between the left side and the right side is Δp.

#### Step 3: Putting a number on Δp

A proton outside the matrix is pushed inward for two reasons:

1. **Voltage (Δψ, "delta psi").** The matrix is negative compared with the IMS, so it attracts the positive H⁺.
2. **Concentration (ΔpH).** The matrix has a higher pH, meaning fewer H⁺, so protons tend to move in.

Counting both as positive when they push H⁺ **into** the matrix:

$$
\Delta p = \Delta\psi + 60\ \text{mV} \times \Delta pH \qquad \Delta pH = pH_{matrix} - pH_{IMS}
$$

(The factor 60 mV per pH unit is rounded. It is slightly lower at 25 °C and slightly higher at 37 °C.)

The free energy released when one mole of H⁺ moves in is:

$$
\Delta G_{H^+} = -F\,\Delta p \qquad F = 96.5\ \text{kJ per volt per mole}
$$

#### Step 4: The invariant rule

If $n$ protons pass through the synthase for each ATP made, synthesis runs forward only when the protons pay more than ATP costs:

$$
n \times F \times \Delta p > \Delta G_{ATP\ synthesis}
$$

- **Left side larger:** ATP is made.
- **Equal:** stall, with no net turning.
- **Left side smaller:** the machine runs **backward**, splitting ATP and pumping H⁺ out.

In mammalian mitochondria, the synthase uses **8 H⁺ per 3 ATP**, so $n = 8/3 \approx 2.7$.

---

#### Worked Example (complete)

**Given:** Δψ = 160 mV (matrix negative), matrix pH 7.75, IMS pH 7.00, ATP synthesis ΔG = +50 kJ/mol, $n = 8/3$. Can ATP be made?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. pH difference | 7.75 − 7.00 = 0.75 | The matrix has fewer H⁺, so this pushes inward |
| 2. Convert to mV | 0.75 × 60 = 45 mV | Puts concentration and voltage in the same unit |
| 3. Add | Δp = 160 + 45 = **205 mV** | Both push the same way |
| 4. Energy per mole H⁺ | 96.5 × 0.205 = **19.8 kJ released** | Convert mV to V first |
| 5. Energy per ATP | 19.8 × 8/3 = **52.8 kJ** | Several protons share the cost of one ATP |
| 6. Compare | +50 − 52.8 = **−2.8 kJ/mol** | A negative total means forward |

**Conclusion:** synthesis is favorable, but only by a small margin. One proton (19.8 kJ) could never pay for one ATP (50 kJ) on its own.

#### Faded Example (you fill the gaps)

> [!question] Complete the steps  
> Δψ = 130 mV, matrix pH 7.90, IMS pH 7.40, ATP synthesis ΔG = +50 kJ/mol.
>
> 1. Δp = 130 + (____ × 60) = ____ mV
> 2. Energy per mole H⁺ = ____ kJ
> 3. With $n = 8/3$, energy per ATP = ____ kJ, so the direction is ____
> 4. With a different synthase where $n = 10/3$, the direction is ____

> [!check]- Answer & Why
>
> 1. Δp = 130 + (0.50 × 60) = **160 mV**.
> 2. 96.5 × 0.160 = **15.4 kJ**.
> 3. 15.4 × 8/3 = **41.2 kJ**, which is less than 50. The total for synthesis is +8.8 kJ/mol, so the machine **runs backward** and splits ATP.
> 4. 15.4 × 10/3 = **51.5 kJ**, which exceeds 50, so **ATP is made** (margin 1.5 kJ/mol).
>
> **Why:** the gradient is identical in parts 3 and 4. Spending more protons per ATP collects more energy for each one, so synthesis still works at a weaker Δp. The price is fewer ATP per proton.

---

### First-Principles Mechanism & Misconceptions

#### Why the membrane must be sealed

Δp is a **difference between two compartments**. With only one connected pool of water, there is no difference to use.

The inner membrane works because H⁺ is charged and crosses the oily core very poorly on its own. That leaves proteins as the main way back. Any other route back is a **leak**: the energy becomes heat and no ATP is made by that proton.

#### The machine: a rotor and a stator

A **rotor** is the part that turns. A **stator** is the part held still. ATP synthase has both, arranged in two sections:

- **F₀**, inside the membrane, is where protons flow.
- **F₁**, sticking into the matrix, is where ATP is made.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 430" role="img" aria-label="ATP synthase structure and proton path (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>ATP synthase structure and proton path (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="430" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">ATP synthase (svg_diagram)</text>  
<rect x="0" y="140" width="640" height="62" fill="`#f3e2b8`" />  
<text x="20" y="55" fill="`#111111`" font-weight="bold">Intermembrane space</text>  
<text x="20" y="73" fill="`#111111`">more H+, more positive</text>  
<text x="20" y="175" fill="`#111111`">inner membrane</text>  
<text x="20" y="388" fill="`#111111`" font-weight="bold">Matrix</text>  
<text x="20" y="406" fill="`#111111`">fewer H+, more negative</text>  
<g fill="`#8fbce6`" stroke="`#1f4e79`" stroke-width="1.5"><rect x="252" y="138" width="29" height="66" rx="9" /><rect x="282" y="138" width="29" height="66" rx="9" /><rect x="312" y="138" width="29" height="66" rx="9" /><rect x="342" y="138" width="29" height="66" rx="9" /></g>  
<rect x="374" y="138" width="70" height="66" rx="8" fill="`#c9c9c9`" stroke="`#444444`" stroke-width="1.5" />  
<rect x="299" y="204" width="24" height="96" fill="`#5a93c9`" stroke="`#1f4e79`" />  
<g fill="`#cfe8c4`" stroke="`#2e6b2e`" stroke-width="1.5"><circle cx="265" cy="315" r="38" /><circle cx="357" cy="315" r="38" /><circle cx="311" cy="350" r="38" /></g>  
<text x="260" y="320" text-anchor="middle" fill="`#111111`">Loose</text>  
<text x="362" y="320" text-anchor="middle" fill="`#111111`">Tight</text>  
<text x="311" y="362" text-anchor="middle" fill="`#111111`">Open</text>  
<path d="M444,192 C505,225 480,310 395,318" fill="none" stroke="`#777777`" stroke-width="9" />  
<path d="M420,72 L420,160 L376,160" fill="none" stroke="`#c0392b`" stroke-width="3" marker-end="url(#pm-arrow)" />  
<path d="M374,184 L420,184 L420,248" fill="none" stroke="`#c0392b`" stroke-width="3" marker-end="url(#pm-arrow)" />  
<path d="M260,132 Q311,100 362,132" fill="none" stroke="`#c0392b`" stroke-width="2.5" marker-end="url(#pm-arrow)" />  
<text x="430" y="88" fill="`#c0392b`">1. H+ enters</text>  
<text x="311" y="102" text-anchor="middle" fill="`#c0392b`">2. ring turns</text>  
<text x="430" y="262" fill="`#c0392b`">3. H+ exits</text>  
<text x="458" y="132" fill="`#111111`">a subunit (stator)</text>  
<text x="148" y="128" fill="`#111111`">c-ring (rotor)</text>  
<line x1="232" y1="132" x2="258" y2="148" stroke="`#111111`" />  
<text x="162" y="248" fill="`#111111`">γ shaft (rotor)</text>  
<line x1="258" y1="244" x2="297" y2="244" stroke="`#111111`" />  
<text x="490" y="296" fill="`#111111`">peripheral stalk</text>  
<text x="490" y="314" fill="`#111111`">(holds head still)</text>  
<text x="311" y="412" text-anchor="middle" fill="`#111111`">F1 head: three catalytic sites</text>  
</svg>

The drawing is schematic. A mammalian ring has 8 c subunits, and only the front is shown.

#### How proton flow becomes rotation

The **c-ring** is a barrel of identical small proteins. The fixed **a subunit** beside it has two **half-channels**, which are watery paths reaching only partway through the membrane.

1. A proton enters from the IMS through the first half-channel.
2. It binds a glutamate side chain (a –COO⁻ group) on one c subunit, making it neutral.
3. A neutral group can move into the oily membrane, while a charged one resists it. That c subunit can now swing away into the lipid.
4. After riding almost a full turn, it reaches the second half-channel. The proton leaves into the matrix.
5. A fixed positive arginine on the a subunit blocks the shortcut, so protons must take the long way round.

The motion comes from random thermal jiggling. The gradient and the half-channels make forward steps more likely than backward ones.

#### How rotation becomes ATP

The ring turns the **γ (gamma) shaft**, a lopsided rod pushed into the F₁ head. The head cannot spin, so the turning shaft squeezes its three catalytic sites into different shapes (**conformations**). This is the **binding-change mechanism**.

```mermaid
stateDiagram-v2
    Open --> Loose : ADP and Pi enter, shaft turns 120 degrees
    Loose --> Tight : shaft turns 120 degrees, ATP can form
    Tight --> Open : shaft turns 120 degrees, ATP released
```

- **Loose:** ADP and Pᵢ are trapped.
- **Tight:** they are held so snugly that ATP forms with little free energy cost.
- **Open:** the grip is broken and ATP leaves.

The surprise is that most of the energy goes into **releasing** ATP and resetting the sites, not into forming the bond. The three sites are always in three different states, so one full turn (8 H⁺) releases 3 ATP.

You learned that coupling needs a shared intermediate. Here the shared link is a **mechanical state of one protein complex**, not a transferred phosphate group.

#### Running backward

Every step can reverse. If Δp collapses, splitting ATP turns the shaft the other way and pumps H⁺ out. The enzyme is then acting as an **ATPase** (an ATP-splitting enzyme). In 1997, Noji and colleagues attached a glowing filament to the shaft of an isolated F₁, fed it ATP and watched it spin.

#### Misconception 1: "ATP synthase is an ordinary enzyme fed by energy released from the chain"

> [!question] Predict  
> Suppose the ETC is running and releasing energy, but the inner membrane is torn into open sheets. ATP synthase is still sitting next to the complexes. Does it make ATP?

> [!check]- Answer & Why  
> **Refute:** no. Being close to the energy release does not help. The protons pumped from one face simply mix back into the same water, so Δp is about zero.
>
> **Repair:** the chain does not hand energy to the synthase. The chain builds Δp, and the synthase is a **rotary motor** driven by protons flowing down it. The vesicle experiment shows the reverse case too: a gradient with no chain still makes ATP.

#### Misconception 2: "More protons pumped always means proportionally more ATP"

> [!question] Predict  
> In each case 1000 H⁺ are pumped out and Δp stays high enough for synthesis. How many ATP can the synthase make?  
> (a) 8-subunit ring, no leak. (b) 8-subunit ring, 20% of protons leak. (c) 10-subunit ring, no leak.

> [!check]- Answer & Why  
> (a) 1000 ÷ (8/3) = **375 ATP**. (b) 800 ÷ (8/3) = **300 ATP**. (c) 1000 ÷ (10/3) = **300 ATP**.
>
> **Refute:** the same pumping gives different yields.
>
> **Repair:** ATP depends on the protons that actually go **through the synthase**, divided by H⁺ per ATP. It also requires Δp to be above the threshold. Below it, more pumped protons that leak away add no ATP at all. These counts ignore transport costs.

#### Capacity and boundary conditions

The inner membrane is folded into **cristae**, which pack in more area. More area holds more pumps and synthases, so **more ATP per second**. It does not change the energy per proton.

Where the simple model stops:

- **Ring size varies by organism**, so $n$ is not a universal constant.
- **Transport costs extra.** Moving ADP and Pᵢ in and ATP out also draws on Δp. Real H⁺-per-ATP ratios are therefore fractional, and the inequality gives a **margin**, not an exact yield.
- **Use the local ATP ΔG.** The synthase works on matrix ADP, Pᵢ and ATP, whose ratios differ from those in the cytosol.
- **ΔG gives direction, not speed.** Mammalian mitochondria have an inhibitor protein (IF1) that limits reverse running, so a favorable reverse reaction need not be fast.

---

### Contrasting Cases

|  | A: Mammalian mitochondrion | B: Bacterium using O₂ | C: Same kind of bacterium, fermenting without O₂ | Non-example: pyruvate kinase in glycolysis |
| --- | --- | --- | --- | --- |
| Membrane | Inner mitochondrial | Plasma membrane | Plasma membrane | None needed |
| Who builds Δp | ETC | Its own ETC | ATP synthase running backward | No Δp involved |
| H⁺ per ATP | 8/3 | 10/3 (*E. coli*) | 10/3 | Not applicable |
| Direction at synthase | ATP made | ATP made | ATP **split** | Not applicable |
| How ATP arises | Rotary catalysis | Rotary catalysis | Glycolysis supplies it | Direct phosphate transfer |

**What stays the same in A to C:** a sealed membrane, a rotary machine, and the comparison of $nF\Delta p$ with the ATP ΔG.

**What changes:** who supplies the energy, and so which way the rotor turns. In C the cell *spends* ATP to keep Δp for jobs such as importing nutrients.

**Why the last column is not chemiosmosis:** phosphate moves straight from a substrate to ADP (substrate-level phosphorylation). Punching holes in a membrane would not stop that chemical step.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any key.

> [!question] 1. Mechanism recall  
> Trace the causal chain from a proton in the IMS to a released ATP. Include the c-ring, a subunit, γ shaft and three site states.

> [!check]- Answer & Why  
> The proton enters a half-channel in the **a subunit**, then neutralizes a glutamate on a **c subunit**. The **c-ring** rotates, and the proton later exits through the second half-channel into the matrix. The ring turns the **γ shaft** inside the fixed F₁ head. This drives each site through **Open → Loose** (ADP and Pᵢ trapped) **→ Tight** (ATP forms) **→ Open** (ATP released).
>
> **Why it matters:** the link between proton movement and chemistry is mechanical. If your chain had protons reacting directly with ADP, or electrons touching the synthase, revisit the mechanism.

> [!question] 2. Discrimination  
> Which of these make ATP, and which do so chemiosmotically?  
> (a) Sealed vesicles with ATP synthase, ADP and Pᵢ, with the outside suddenly made much more acidic than the inside (F₁ faces the inside).  
> (b) Open membrane fragments with the full ETC, ATP synthase, NADH, O₂, ADP and Pᵢ.  
> (c) A membrane-free solution of pyruvate kinase, phosphoenolpyruvate and ADP.

> [!check]- Answer & Why  
> (a) **Yes, chemiosmotic**, provided Δp is large enough. An artificial pH difference works without any pump. It fades as protons pass through, so ATP production is brief.
>
> (b) **No ATP from the synthase.** Electrons can still reach O₂, but there are no two compartments, so there is no Δp.
>
> (c) **Yes, not chemiosmotic.** This is direct phosphate transfer.

> [!question] 3. Novel transfer  
> A hypothetical bacterium lives in alkaline water. Its interior is 180 mV negative, the outside pH is 9.0 and the inside pH is 8.0. ATP synthesis costs +50 kJ/mol. Find Δp. Would an 8-subunit or a 15-subunit c-ring permit synthesis?

> [!check]- Answer & Why  
> The inside now has **more** H⁺ than the outside, so the pH term opposes entry: ΔpH = 8.0 − 9.0 = −1.0.
>
> Δp = 180 − 60 = **120 mV**, giving 96.5 × 0.120 = **11.6 kJ per mole H⁺**.
>
> - 8-ring: 11.6 × 8/3 = **30.9 kJ**, less than 50. No synthesis.
> - 15-ring: 15 H⁺ per 3 ATP means $n = 5$, so 11.6 × 5 = **57.9 kJ**. Synthesis is possible.
>
> **Why:** voltage and pH can oppose each other. A larger ring collects more protons per ATP and so works with a smaller Δp.

> [!question] 4. Perturbation  
> Mammalian mitochondria are making ATP. You remove all O₂. Predict, in order, what happens to electron flow, proton pumping, Δp and the synthase. ATP remains in the matrix.

> [!check]- Answer & Why  
> Electrons have no terminal acceptor, so the chain **backs up** and carriers become reduced. **Pumping stops.** Protons still returning across the membrane make **Δp fall**. Once $nF\Delta p$ drops below the ATP ΔG, the synthase **reverses**: it splits ATP and pumps H⁺ out, holding up a smaller Δp.
>
> **Why:** direction is set by the inequality, not by the enzyme's name. IF1 can limit how fast this reverse running consumes ATP.

> [!question] 5. Spiral link  
> Compare ATP synthase with the Na⁺/K⁺-ATPase. Give one shared principle and one difference in mechanism.

> [!check]- Answer & Why  
> **Shared:** both interconvert ATP free energy and an ion gradient, both can run in either direction, and both stall when the two free energies balance.
>
> **Different:** the Na⁺/K⁺ pump is phosphorylated by ATP and alternates between E1 and E2-P states. ATP synthase forms **no phosphorylated enzyme intermediate** and couples through **rotation**. In normal operation the Na⁺/K⁺ pump spends ATP to build gradients, while the mitochondrial synthase spends a gradient to build ATP.

---

### Retention Anchors

**Primitives**

- $\Delta p = \Delta\psi + 60\ \text{mV} \times \Delta pH$, with both terms signed by whether they push H⁺ in.
- Energy released per mole of H⁺ is $F\Delta p$, about 19 to 20 kJ at a typical mitochondrial Δp.
- Forward synthesis requires $nF\Delta p > \Delta G_{ATP}$, with $n = 8/3$ at the mammalian synthase.

**Causal edges**

- Electron flow → H⁺ pumping → Δp → c-ring turns → γ shaft turns → site shapes change → ATP released.
- Membrane not sealed → no Δp → no chemiosmotic ATP.
- Δp too low → rotor reverses → ATP split, H⁺ pumped out.
- More cristae area → more machines → more capacity, same energy per proton.

**Refuted**

- ✗ "The chain feeds energy to the synthase." ✓ They are linked only through Δp.
- ✗ "More pumped protons always means proportionally more ATP." ✓ Yield depends on H⁺ per ATP, leaks and whether Δp clears the threshold.
