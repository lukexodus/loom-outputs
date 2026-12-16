## The Electron Transport Chain: A Redox Ladder in the Inner Membrane

### Advance Organizer

**Where you are:** glycolysis → pyruvate dehydrogenase → citric acid cycle → **electron transport chain (this unit)** → ATP synthase (next unit).

**The problem:** the earlier stages strip electrons from fuel and load them onto the carriers NAD⁺ and FAD, giving NADH and FADH₂. The cell has only a small supply of these carriers. Unless the electrons are unloaded, the cycle runs out of empty carriers and stops. The electron transport chain unloads them, and uses the energy released to push protons (H⁺) across a membrane.

**Quick refreshers**

- **Citric acid cycle:** it oxidizes the two-carbon acetyl group to CO₂ and hands the electrons to NAD⁺ and FAD.
- **Reduction potential (E°′):** it measures how strongly a substance pulls electrons, and electrons flow toward the more positive value.
- **Electrochemical gradient:** an ion can store energy through both a concentration difference and a voltage.
- **Compartment:** a sealed membrane lets the two sides hold different pH values and voltages.

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Matrix | The innermost space of the mitochondrion, where the citric acid cycle runs |
| Inner membrane | The sealed membrane around the matrix |
| Intermembrane space | The gap between the inner and outer membranes |
| Protein complex (I to IV) | A large cluster of proteins in the inner membrane that passes electrons along using built-in metal and vitamin-derived groups |
| Ubiquinone (**Q**) | A small greasy molecule that moves within the membrane and carries 2 electrons; its loaded form is QH₂ |
| Cytochrome c (**cyt c**) | A small iron-containing protein on the intermembrane-space face that carries 1 electron |
| Terminal acceptor | The last substance to receive the electrons |

> [!question] Entry Prediction  
> Mitochondria are steadily using fuel and O₂. A drug jams **Complex III**, in the middle of the chain: NADH → I → Q → **III ✗** → cyt c → IV → O₂.  
> After the jam, do Q and cyt c each become more loaded with electrons or more empty? What happens to O₂ use? Write down your guess.

> [!check]- Answer & Why  
> Q becomes **more loaded** (reduced), cyt c becomes **more empty** (oxidized), and O₂ use falls sharply. Q can still receive electrons but cannot pass them on. Cyt c can still pass its electrons to Complex IV but receives no new ones. You will trace this step by step below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete experiment

Picture isolated mitochondria in a closed chamber fitted with an O₂ sensor and a pH meter. This is a simplified version of real laboratory experiments.

1. You add a fuel that produces NADH in the matrix. The O₂ level falls.
2. When O₂ runs out, NADH stays high and fuel oxidation stops.
3. You inject a small puff of O₂. Under suitable conditions, the solution outside briefly becomes **more acidic**, then drifts back.

So O₂ is needed to empty NADH, and using that O₂ moves H⁺ out of the matrix. (The outer membrane lets H⁺ through, so the outside solution reports what happens in the intermembrane space.)

#### Step 2: A picture of who sits where

```mermaid
flowchart TB
  subgraph IMS["Intermembrane space"]
    H["H+ builds up here"]
    C["cyt c (1 electron)"]
  end
  subgraph IM["Inner membrane"]
    I["Complex I"]
    II["Complex II"]
    Q["Q / QH2 pool (2 electrons)"]
    III["Complex III"]
    IV["Complex IV"]
  end
  subgraph MX["Matrix"]
    N["NADH becomes NAD+"]
    S["Succinate becomes fumarate"]
    O["O2 + 4 H+ + 4 electrons gives 2 H2O"]
  end
  N -->|"electrons"| I
  S -->|"electrons"| II
  I -->|"electrons"| Q
  II -->|"electrons"| Q
  Q -->|"electrons"| III
  III -->|"electrons"| C
  C -->|"electrons"| IV
  IV -->|"electrons"| O
  I -.->|"4 H+ per pair"| H
  III -.->|"4 H+ per pair"| H
  IV -.->|"2 H+ per pair"| H
```

Solid arrows are electrons. Dashed arrows are protons leaving the matrix side. Complex II is the succinate dehydrogenase you met in the citric acid cycle; its FAD picks up the electrons and passes them to Q.

#### Step 3: The same chain as an energy ladder

Now place each carrier by its E°′. Negative values go at the top, so "electrons move toward more positive E°′" looks like falling.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 430" role="img" aria-label="Redox ladder of the electron transport chain (svg_diagram)" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Redox ladder of the electron transport chain (svg_diagram)</title>  
<text x="10" y="22" fill="currentColor" font-weight="bold">Redox ladder (svg_diagram): E°′ in volts, electrons fall downward</text>  
<line x1="55" y1="50" x2="55" y2="410" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="48" y="54">−0.4</text><text x="48" y="165">0.0</text><text x="48" y="276">+0.4</text><text x="48" y="387">+0.8</text></g>  
<g stroke="`#3b82f6`" stroke-width="5"><line x1="90" y1="72" x2="200" y2="72" /><line x1="90" y1="169" x2="200" y2="169" /><line x1="250" y1="172" x2="340" y2="172" /><line x1="370" y1="230" x2="460" y2="230" /><line x1="480" y1="388" x2="610" y2="388" /></g>  
<g stroke="`#d9730d`" stroke-width="2" marker-end="url(#etc-arrow)"><line x1="200" y1="74" x2="262" y2="169" /><line x1="201" y1="170" x2="248" y2="172" /><line x1="340" y1="175" x2="380" y2="227" /><line x1="460" y1="233" x2="525" y2="385" /></g>  
<g fill="currentColor"><text x="90" y="63">NADH −0.32</text><text x="90" y="159">succinate +0.03</text><text x="250" y="192">Q +0.04</text><text x="370" y="250">cyt c +0.25</text><text x="480" y="410">O₂ → H₂O +0.82</text></g>  
<g fill="currentColor"><text x="240" y="100" font-weight="bold">Complex I</text><text x="240" y="117">−69 kJ · 4 H⁺</text><text x="90" y="205" font-weight="bold">Complex II</text><text x="90" y="222">−2 kJ · 0 H⁺</text><text x="375" y="170" font-weight="bold">Complex III</text><text x="375" y="187">−41 kJ · 4 H⁺</text><text x="515" y="290" font-weight="bold">Complex IV</text><text x="515" y="307">−110 kJ · 2 H⁺</text></g>  
</svg>

The values are rounded textbook standard potentials. The energies are per mole of electron **pairs**.

#### Worked Example: how much energy from NADH to O₂?

The rule is

$$
\Delta G^{\circ\prime} = -nF\,\Delta E^{\circ\prime}, \qquad \Delta E^{\circ\prime} = E^{\circ\prime}_{\text{acceptor}} - E^{\circ\prime}_{\text{donor}}
$$

1. **Name donor and acceptor**, because direction fixes the sign. NADH gives the electrons; O₂ receives them.
2. **Find the voltage gap:** $+0.82 - (-0.32) = +1.14$ V.
3. **Count the electrons:** NADH gives 2, so $n = 2$.
4. **Convert to energy** with $F \approx 96.5$ kJ per volt per mole:

$$
\Delta G^{\circ\prime} = -(2)(96.5)(1.14) \approx -220 \text{ kJ/mol}
$$

The same calculation for each step gives:

| Step | $\Delta E^{\circ\prime}$ (V) | $\Delta G^{\circ\prime}$ (kJ/mol) |
| --- | --- | --- |
| NADH → Q (Complex I) | 0.36 | about −69 |
| Q → cyt c (Complex III) | 0.21 | about −41 |
| cyt c → O₂ (Complex IV) | 0.57 | −110 |
| **Total** | **1.14** | **−220** |

The steps add up to the total. A different path between the same start and end does not change the overall $\Delta G$.

> [!question] Faded Example: the succinate entrance  
> Succinate/fumarate has E°′ = +0.03 V, and Q/QH₂ has +0.04 V.
>
> 1. Donor and final acceptor: succinate and ______.
> 2. Calculate $\Delta E^{\circ\prime}$ and $\Delta G^{\circ\prime}$ for succinate → O₂.
> 3. Calculate $\Delta G^{\circ\prime}$ for the Complex II step alone (succinate → Q).
> 4. Moving 1 mole of H⁺ out of a working mitochondrion costs roughly 15 to 19 kJ. Can Complex II pump any?

> [!check]- Answer & Why
>
> 1. O₂.
> 2. $\Delta E^{\circ\prime} = 0.82 - 0.03 = 0.79$ V, so $\Delta G^{\circ\prime} = -(2)(96.5)(0.79) \approx -152$ kJ/mol.
> 3. $\Delta E^{\circ\prime} = 0.01$ V, so $\Delta G^{\circ\prime} \approx -2$ kJ/mol.
> 4. No. About 2 kJ is far short of even one proton's cost. Complex II is an **entrance** into the Q pool, not a pump. Succinate's electrons therefore skip Complex I and get only 4 + 2 = **6 H⁺**, compared with 10 for NADH.

#### Step 4: The invariant rule

> Electrons move from carriers with lower E°′ to carriers with higher E°′. Where a step releases enough free energy, a complex can use part of it to move H⁺ from the matrix to the intermembrane space.

### First-Principles Mechanism & Misconceptions

#### Why a chain at all?

The sign of $\Delta G$ sets direction, never speed. NADH and O₂ strongly "want" to react, yet NADH dissolved in aerated water reacts only very slowly. The complexes provide a fast route by holding electron-passing groups close together in a fixed arrangement.

The route also divides one large drop into smaller ones. Each pumping complex is built so that electron transfer is linked to proton movement. If the electrons jumped straight to O₂ with no such link, the energy would leave as heat.

#### How can moving electrons move protons?

Two simplified pictures are enough here:

- **Shape change (Complexes I and IV):** gaining and losing electrons shifts the protein's shape and which side its H⁺-binding sites face. This resembles the alternating access of a pump, powered by redox energy instead of ATP.
- **Ferrying (Complex III with Q):** QH₂ carries H⁺ along with its electrons and releases them on the intermembrane-space side. The full bookkeeping is called the **Q cycle** and is not needed here.

**Energy check:** 10 H⁺ × 15 to 19 kJ is about 150 to 190 kJ, which fits within the 220 kJ available. Apply this check to the whole chain. It does not work by simply multiplying proton counts at Complexes III and IV, because some of their H⁺ movements carry charge differently.

#### Where the electrons end up

$$
\text{O}_2 + 4e^- + 4\text{H}^+ \rightarrow 2\,\text{H}_2\text{O}
$$

One O₂ takes four electrons, so it empties **two** NADH. O₂ has a very positive E°′, which makes it a strong final puller.

#### The chain as a state machine

Each carrier has two states, **reduced** (loaded) and **oxidized** (empty):

- empty + electron from upstream → loaded
- loaded + an empty carrier downstream → empty

A handoff needs **both** a loaded giver and an empty receiver. In a working chain each carrier is partly loaded, at a steady state where inflow equals outflow, like a leaky bucket.

#### Worked trace: jam Complex III

| Tick | What happens | Cause |
| --- | --- | --- |
| 0 | Electrons cannot leave Q through III | The jam |
| 1 | Q fills up as QH₂ | Inflow continues, outflow stopped |
| 1 | Cyt c empties | IV still drains it, with no refill |
| 2 | I and II cannot unload | No empty Q to receive electrons |
| 3 | NADH rises, NAD⁺ falls, succinate builds up | Complexes I and II have stalled |
| 4 | O₂ use and proton pumping nearly stop | No electrons reach IV; I and III cannot transfer |

**The rule:** behind a block, carriers become **more reduced**. Ahead of it, they become **more oxidized**. This is the crossover rule you used for metabolic pathways.

Notice that Complex I stops pumping even though the drug never touched it. In a series, a blocked exit stops what feeds it.

If there is no O₂, the block is at the very end. Cyt c, Q, and NADH **all** back up toward the fully reduced state.

> [!question] Faded trace: jam Complex I  
> Complex I is completely blocked, but both NADH-producing fuel and succinate are supplied. Compared with before, fill in "more reduced" or "more oxidized":
>
> - NADH: ______
> - Q pool: ______
> - Cyt c: ______
>
> Does O₂ use stop? How many H⁺ are pumped per electron pair still flowing?

> [!check]- Answer & Why
>
> - NADH is **more reduced**, since it is behind the block.
> - Q is **more oxidized**: it lost one of its two inputs while its exit still works. It is not empty, because Complex II still feeds it.
> - Cyt c is **more oxidized**, because less electron flow reaches it.
>
> O₂ use **continues at a lower rate** through II → Q → III → cyt c → IV. Each succinate electron pair pumps **6 H⁺**. The chain has two entrances, so blocking one does not close the other.

#### Misconception 1: "The complexes make ATP"

**Predict:** purified Complex IV is placed in a sealed lipid bubble with reduced cyt c outside and O₂ present. No ADP and no other enzyme is added. What happens?

**Refute:** electrons flow to O₂ and H⁺ is pumped across the bubble's membrane, but no ATP appears. Nothing in the complex joins ADP to phosphate.

**Repair:** the chain's product is a **proton gradient** (plus water and some heat). A separate enzyme, **ATP synthase**, makes the ATP. How it does so is the next unit.

#### Misconception 2: "The O₂ we inhale becomes the CO₂ we exhale"

**Predict:** you breathe O₂ labeled with a heavy, traceable oxygen atom. Which product carries the label first: CO₂ or water?

**Refute:** water. Complex IV turns O₂ directly into H₂O.

**Repair:** CO₂ is released by pyruvate dehydrogenase and the citric acid cycle. Its atoms come from the fuel and from water used along the way. A labeled atom could later reach CO₂, but only after first becoming part of the body's water.

#### When the model applies, and where it breaks

- **E°′ is a standard value** (1 M, pH 7). Real potentials shift with the loaded-to-empty ratio, so real $\Delta G$ values differ from those above.
- **E°′ gives the downhill direction, not the wiring or speed.** Protein arrangement decides which carriers can actually exchange electrons.
- **Proton counts are consensus figures** that experiments have refined, and the Q cycle is simplified here.
- **Block predictions assume** steady fuel supply. A partial block gives smaller shifts in the same directions.
- **This is the mitochondrial chain.** Many bacteria and plants have extra or different carriers.

### Contrasting Cases

All three cases reoxidize a carrier by moving electrons downhill.

| Feature | A: NADH → chain → O₂ | B: succinate (FAD) → chain → O₂ | C (non-example): NADH → pyruvate |
| --- | --- | --- | --- |
| Entrance | Complex I | Complex II | No chain; one enzyme in the cytosol |
| Final acceptor | O₂ | O₂ | Pyruvate, forming lactate |
| $\Delta G^{\circ\prime}$ (kJ/mol) | −220 | −152 | about −25 (E°′ of acceptor −0.19 V) |
| H⁺ pumped per pair | 10 | 6 | 0 |
| Carrier emptied | NAD⁺ restored | Enzyme-bound FAD restored | NAD⁺ restored |

**What separates them:** A and B differ in where they enter, which changes how many pumps the electrons pass. C is a redox transfer that restores NAD⁺ but is **not** an electron transport chain: it has no membrane carriers and pumps nothing.

### Exit Check (Unassisted Production)

Answer each from memory before opening the key.

> [!question] 1. Mechanism recall and calculation  
> Order these by the direction electrons travel: O₂ (+0.82 V), cyt c (+0.25 V), NADH (−0.32 V), Q (+0.04 V). Name the complex for each handoff and say which pump H⁺. Then calculate $\Delta G^{\circ\prime}$ for 2 electrons going from QH₂ to O₂.

> [!check]- Answer & Why  
> NADH → Q (Complex I, pumps 4) → cyt c (Complex III, 4) → O₂ (Complex IV, 2). The order follows rising E°′.
>
> $\Delta E^{\circ\prime} = 0.82 - 0.04 = 0.78$ V, so $\Delta G^{\circ\prime} = -(2)(96.5)(0.78) \approx -151$ kJ/mol. This matches the sum of the III and IV steps.

> [!question] 2. Discrimination  
> Sample X has reduced NADH, reduced Q, and reduced cyt c. Sample Y has reduced NADH, reduced Q, and **oxidized** cyt c. Both use almost no O₂. Where is each problem?

> [!check]- Answer & Why  
> **X:** at the exit, meaning Complex IV is blocked or O₂ is absent, because everything back to NADH is loaded. **Y:** at Complex III, between the loaded Q and the empty cyt c. The boundary where "reduced" changes to "oxidized" locates the block. Low O₂ use alone cannot tell them apart.

> [!question] 3. Novel transfer  
> In mitochondria with Complex III blocked, you add an artificial chemical that hands electrons directly to cyt c. Predict O₂ use, the state of Q, and the number of H⁺ pumped per electron pair from this chemical.

> [!check]- Answer & Why  
> O₂ use **resumes**, because Complex IV and O₂ are intact and cyt c is being refilled. Q **stays reduced**, because its exit is still blocked. Only Complex IV pumps, giving **2 H⁺** per pair, since the electrons entered below the other two pumps.

> [!question] 4. Repair the claim  
> A classmate says: "Complex I uses oxygen to make ATP and releases CO₂." Correct every error.

> [!check]- Answer & Why  
> Complex I moves electrons from NADH to Q and pumps H⁺. It does not touch O₂, make ATP, or release CO₂. O₂ is reduced to water at Complex IV, ATP synthase makes ATP, and CO₂ comes from pyruvate dehydrogenase and the citric acid cycle.

> [!question] 5. Spiral link: fermentation  
> A muscle cell runs out of O₂. Explain why the citric acid cycle stalls while glycolysis can keep going.

> [!check]- Answer & Why  
> Without O₂ the chain backs up, so matrix NADH is not reoxidized. The cycle's dehydrogenases lack NAD⁺ and are also inhibited by NADH, and succinate dehydrogenase has no empty Q. Glycolysis runs in the cytosol, where reducing pyruvate to lactate restores NAD⁺ for the GAPDH step. It continues with a net of only 2 ATP per glucose.

### Retention Anchors

**Primitives**

- Carrier: either reduced (loaded) or oxidized (empty).
- Order of travel: rising E°′, from NADH (−0.32 V) to O₂ (+0.82 V).
- Energy: $\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime}$; NADH to O₂ is about −220 kJ/mol.
- Pumps: I, III, IV move 4, 4, 2 H⁺ per pair. II moves none.

**Causal edges**

- Electrons fall down the E°′ ladder → free energy is released → Complexes I, III, IV pump H⁺.
- Block → upstream more reduced, downstream more oxidized.
- No O₂ → chain backs up → NAD⁺ is not restored in the matrix → cycle stalls.
- Entry through Complex II → skips Complex I → 6 H⁺ instead of 10.

**Refuted**

- ✗ "The complexes make ATP." They pump protons; ATP synthase makes ATP.
- ✗ "Inhaled O₂ becomes exhaled CO₂." O₂ becomes water.
