## Shared Pools and Supply–Demand Coupling Across Pathways

### Advance Organizer

**Where this fits.** Chapters 6–8 built the energy machines one at a time:

- glycolysis in the cytosol
- the citric acid cycle in the mitochondrial matrix
- the electron transport chain and ATP synthase in the inner membrane
- the light reactions and carbon-fixing cycle in the chloroplast

This unit shows that those machines are not independent. They share a few chemical "bank balances." It is the hinge into the final two units, where you predict the system-wide effect of a perturbation.

**The problem it solves.** When you start sprinting, glycolysis, the cycle and the chain all speed up within seconds, in a reliable order. No clock, no wire and no shared intermediate molecule connects the chain's proteins to glycolysis's enzymes. So what carries the message?

**Three terms, pre-trained.**

- A **pool** is a set of interconvertible forms of a molecule whose *total* stays roughly constant while the *split* changes. ATP and ADP + Pi form one pool. NADH and NAD⁺ form another. NADPH and NADP⁺ form a third.
- We describe a pool by its **ratio**, such as ATP:ADP. Δp (the proton gradient) is also a pool, but of stored gradient rather than molecules.
- A **signal** is a pool reading that an enzyme or machine responds to.

**Refreshers (one sentence each).**

- *ch08.it05:* O₂ competes with CO₂ at Rubisco's active site, so heat and closed stomata raise the O₂:CO₂ ratio and divert carbon into wasteful photorespiration.
- *ch07.it06:* ADP availability sets ATP synthase flux, which sets proton return, which sets Δp, which sets electron flow and O₂ use; uncouplers collapse Δp so respiration speeds up while ATP synthesis falls.
- *ch06.it05:* Block step *k* and the metabolites before it pile up, those after it fall, and flux drops to the new bottleneck.

**What is new here.** (1) Shared pools couple pathways that never touch chemically. (2) Demand drives a cascade through those pools. (3) The roles of "source" and "sink" swap between day and night in a photosynthetic cell.

**Boundary.** We treat each compartment as well mixed and ignore hormones and gene expression.

> [!question] Entry Prediction  
> A resting muscle fiber starts a sprint, and its ATP use jumps many-fold within seconds. Nobody "tells" the mitochondria, yet their O₂ use rises to match. Commit to answers before reading on:
>
> 1. Which molecule's level changes *first*, and in which direction?
> 2. Order these by when they speed up: electron transport chain, ATP synthase, citric acid cycle.
> 3. Once the fiber settles at its new pace, is the ATP level much lower than at rest, or nearly the same?

> [!check]- Answer & Why
>
> 1. **ADP (with Pi) rises.** Myosin and ion pumps hydrolyze ATP → ADP + Pi faster than ATP is remade.
> 2. **ATP synthase first, then the chain, then the cycle.** Synthase needs ADP as its substrate. Faster proton return through synthase eases the chain's back-pressure, so the chain speeds up. A faster chain oxidizes NADH to NAD⁺, which frees the cycle's dehydrogenases (enzymes that strip electrons onto NAD⁺).
> 3. **Nearly the same.** Take 5000 µM ATP and 50 µM ADP, and hydrolyze just 50 µM. ATP falls only 1%, but ADP doubles. Flux changes many-fold while the big member of the pool barely moves. The pool works like a float valve: a tiny dip is enough to open the inflow.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 — Concrete: a row of tanks with float valves

Picture three water tanks in a line. A pump with a **float valve** feeds each tank from the one upstream. The float opens the valve wider when the tank's level drops and closes it when the tank is full. At the far end, a tap drains Tank 3.

Open the tap. Tank 3 dips slightly, so its float opens, so water leaves Tank 2 faster. Tank 2 dips slightly, so its float opens, and Tank 1 drains faster. **Water moves downstream, but the "need more" message moves upstream.** At the new steady state, inflow equals outflow at every tank, all flows are larger, and every level sits just a little lower.

Two cell-specific upgrades make the analogy accurate:

- The water is **recycled**. NAD⁺ made by the chain is the same stuff the cycle needs to make more NADH. ADP made by work is what synthase needs to make ATP. The loop is closed.
- The "float valves" are enzymes that respond to a pool ratio through saturating curves. The analogy breaks if you picture a literal float.

#### Step 2 — Representational: the cell's tanks

| Pool | Charged form made by | Spent by | Who reads it, and how |
| --- | --- | --- | --- |
| ATP : ADP | ATP synthase; substrate-level steps | All ATP-using work | Synthase needs ADP; PFK-1 is inhibited by ATP and activated by ADP and AMP; PDH and the cycle dehydrogenases are inhibited by ATP and activated by ADP |
| NADH : NAD⁺ | GAPDH, PDH, cycle dehydrogenases | Complex I (chain); fermentation | GAPDH and the cycle need NAD⁺ and are braked by NADH |
| Δp | Chain (complexes I, III, IV) | ATP synthase; leak; transporters | The chain: high Δp makes each proton pumped costlier |

Diagram legend: solid arrows are flows of matter or energy, and dashed arrows are signal reads.

```mermaid
flowchart LR
  GLC["Glucose"] --> GLY["Glycolysis"]
  GLY -->|"pyruvate"| CYC["Pyruvate oxidation + citric acid cycle"]
  GLY -->|"makes NADH"| NADH(["Pool: NADH : NAD+"])
  CYC -->|"makes NADH"| NADH
  NADH -->|"electrons"| ETC["Electron transport chain"]
  OXY["O2"] --> ETC
  ETC -->|"pumps H+"| DP(["Pool: proton gradient Δp"])
  DP -->|"H+ flows back"| SYN["ATP synthase"]
  SYN -->|"makes ATP"| ATP(["Pool: ATP : ADP"])
  ATP -->|"ATP spent"| WORK["ATP-using work"]
  WORK -->|"returns ADP + Pi"| ATP
  ATP -.->|"ADP level read"| SYN
  DP -.->|"back-pressure read"| ETC
  NADH -.->|"NADH and NAD+ read"| CYC
  NADH -.->|"NAD+ read by GAPDH"| GLY
  ATP -.->|"ATP, ADP, AMP read by PFK-1"| GLY
```

[Inference: teaching simplification] Cytosolic and matrix NADH are really separate pools linked by shuttles. They are drawn as one here.

#### Worked Example 1 — ATP demand rises (full trace)

Start state: the fiber is at rest. Every pool is steady, ATP:ADP is high, and Δp is high (about 0.20 V). Now work begins.

1. **Work spends ATP faster.** The pool shifts toward ADP (ADP doubles in the earlier arithmetic).
2. **Synthase reads ADP.** More ADP fills its binding sites, so F₁ cycles faster and protons return faster through F₀. *Why:* the rate rises with substrate along a saturating curve.
3. **Δp sags slightly.** Protons now leave the gradient faster than the chain pumps them in.
4. **The chain reads Δp.** Pumping against a slightly lower Δp costs less energy per H⁺, so each redox step proceeds further downhill. Electrons flow faster and O₂ use rises.
5. **NADH:NAD⁺ falls.** The chain is removing electrons from NADH faster.
6. **The cycle and PDH read NADH:NAD⁺.** There is more NAD⁺ (their electron acceptor) and less NADH (their own brake), so acetyl-CoA burns faster. ADP and Ca²⁺ also activate these enzymes.
7. **Glycolysis reads NAD⁺ and AMP/ADP.** GAPDH gets the NAD⁺ it needs, PFK-1 sees more ADP and AMP and less ATP inhibition, and glucose flux rises.
8. **New steady state.** Every stage now carries the same larger flux, with each pool shifted only slightly.

Steps 1 to 7 run *against* the direction the carbon flows.

#### Step 3 — Abstract: the invariant rules

1. **Pool-as-signal rule.** A machine that makes a pool's charged form (ATP, NADH, Δp) and uses its discharged form (ADP, NAD⁺) speeds up when the pool is more discharged and idles when it is full.
2. **Direction rule.** In a recycling loop, the stage that *recycles* the carrier is the bottleneck for the stage before it. So demand at the end of a chain sets the pace upstream. Matter flows one way, and the rate-setting signal travels the other.
3. **Diagnostic rule.** Read the pools to see which side is limiting.
   - *Demand-limited:* reduced carriers (high NADH:NAD⁺), high ATP:ADP and high Δp mean the system is idling for lack of demand.
   - *Supply-limited:* oxidized carriers, low ATP:ADP and low Δp mean the system is starved of fuel or light.

Both rules hold only while capacity lasts. **Capacity** is the maximum rate when every enzyme copy is busy ($V_{max}$). Past it, pools drain and flux plateaus.

> [!question] Faded Example A — An uncoupler arrives  
> Same resting fiber. 2,4-dinitrophenol (DNP) carries H⁺ across the inner membrane, so protons leak back into the matrix without passing through ATP synthase. Steps 1–2 are given; complete 3–6.
>
> 1. *(Given)* Proton leak drains Δp.
> 2. *(Given)* The chain reads the lower Δp: less back-pressure, so it speeds up.
> 3. What happens to O₂ use and to NADH:NAD⁺?
> 4. What do the cycle and glycolysis do, and which pool tells them?
> 5. What happens to ATP:ADP, and why can't the faster chain fix it?
> 6. Where does the energy go?

> [!check]- Answer & Why  
> 3. **O₂ use rises and NADH:NAD⁺ falls.** The chain's brake is gone, so it oxidizes NADH at its fastest.  
> 4. **Both speed up.** The cycle reads low NADH and high NAD⁺. Glycolysis reads high ADP and AMP (PFK-1) and regenerated NAD⁺ (GAPDH). Fuel burns much faster.  
> 5. **ATP:ADP falls.** Δp is too low for synthase to make ATP at a useful rate. At 0.15 V, for example, only about 39 kJ/mol is available per ATP, below the cell's roughly 50–60 kJ/mol requirement. The pools shout "make ATP" and every dependent machine obeys, but the faster flux cannot satisfy the demand because the leak, not the cell, is draining Δp.  
> 6. **Heat.** The redox free energy that would have charged Δp is released as heat.

### Same Circuit, New Battery: the Photosynthetic Cell

A chloroplast has the same structure as the mitochondrion's circuit, with the energy source changed. **Light**, not fuel, is the supply. The pools are NADPH:NADP⁺, stromal ATP:ADP, and the thylakoid pH gradient (ΔpH). The Calvin cycle (carbon fixation) is the consumer. Legend: solid arrows are flows and dashed arrows are signal reads.

```mermaid
flowchart LR
  PHO["Photons"] --> LRX["Light reactions: PSII, b6f, PSI"]
  WAT["H2O"] -->|"electrons, releases O2"| LRX
  LRX -->|"pumps H+ into lumen"| DPT(["Pool: thylakoid ΔpH"])
  LRX -->|"reduces NADP+"| NADPH(["Pool: NADPH : NADP+"])
  DPT -->|"H+ flows to stroma"| CSYN["Chloroplast ATP synthase"]
  CSYN -->|"makes ATP"| STATP(["Pool: stroma ATP : ADP"])
  STATP -->|"ATP spent"| CALV["Calvin cycle"]
  NADPH -->|"electrons spent"| CALV
  CARB["CO2 via Rubisco"] --> CALV
  CALV -->|"returns ADP + Pi"| STATP
  CALV -->|"returns NADP+"| NADPH
  STATP -.->|"ADP level read"| CSYN
  DPT -.->|"back-pressure read"| LRX
  NADPH -.->|"NADP+ available?"| LRX
```

**Reading the pools is the same skill.**

- In dim light, NADP⁺ is plentiful and the ΔpH is low. Electron flow is **supply-limited**, so it tracks photon arrival.
- In bright light with a slow Calvin cycle, NADP⁺ runs short and the lumen turns very acidic. Electron flow is **demand-limited**: the light reactions are throttled by back-pressure even though photons are abundant.

**Worked numeric example.** Model photosynthesis as $P = P_{max}\,\dfrac{I}{K + I}$ with illustrative values $P_{max} = 20$ and $K = 200$ (light $I$ in µmol photons m⁻² s⁻¹):

| Light $I$ | Calculation | $P$ |
| --- | --- | --- |
| 100 | 20·100/300 | 6.7 |
| 200 | 20·200/400 | 10.0 |
| 1000 | 20·1000/1200 | 16.7 |
| 2000 | 20·2000/2200 | 18.2 |

Raising light tenfold from 200 to 2000 gains only 1.8×. The plateau $P_{max}$ is set on the demand side: Rubisco amount and CO₂ supply (ch08.it05). Raise CO₂ and the plateau rises while the light is unchanged. Real curves bend more sharply than this simple hyperbola.

#### Source and sink roles swap

| Role | In the light | At night |
| --- | --- | --- |
| Electron source | Water, split by PSII with photon energy | Stored starch or sucrose, via glycolysis and the cycle |
| Δp builder | Thylakoid chain | Mitochondrial chain |
| ATP maker | Chloroplast synthase, for the Calvin cycle | Mitochondrial synthase, for the whole cell |
| Carbon direction | CO₂ → sugar (sugar pool grows) | Sugar → CO₂ (sugar pool shrinks) |

[Established] Leaf mitochondria keep running in the light at a lower rate, and the table shows only the dominant roles.

> [!question] Faded Example B — Sunset  
> A leaf cell is photosynthesizing at a steady rate. The sun sets. Steps 1–2 are given; complete 3–5.
>
> 1. *(Given)* Photons stop, so electron flow from water through PSII and PSI stops and the thylakoid ΔpH decays.
> 2. *(Given)* The chloroplast synthase loses its driving force, so stromal ATP stops being replenished.
> 3. What happens to the Calvin cycle, and to the pools it reads?
> 4. The cell's ATP-using work (growth, transport, upkeep) continues. Which pool shifts first, and which machine responds?
> 5. Where do the electrons now come from?

> [!check]- Answer & Why  
> 3. **The Calvin cycle stalls.** ATP and NADPH are no longer replenished, so the stromal pools drain toward ADP and NADP⁺. Without them the reduction and regeneration steps slow, and carbon fixation stops. The cycle also has light-dependent enzyme switches that we do not cover here.  
> 4. **Cytosolic ADP rises, and mitochondria respond.** Synthase speeds up, then the chain, then NADH:NAD⁺ falls, then the cycle and glycolysis speed up. This is Worked Example 1 running in a plant cell.  
> 5. **From stored sugar**, which is now the fuel being burned. The source role passes from water-plus-light to starch or sucrose, and the same ATP:ADP pool signal drives the switch.

### First-Principles Mechanism & Misconceptions

#### Why a pool works as a signal

A pool's total is roughly fixed, because the cell cannot make new NAD⁺ in seconds. So **every NADH made consumes an NAD⁺, and every NADH oxidized restores one.** The producer and the consumer move the same ratio in opposite directions, and each reads the result.

Sensitivity comes from the saturating curve (ch00.it02). Let ADP drive synthase as $v = V_{max}\dfrac{[\text{ADP}]}{K + [\text{ADP}]}$, with illustrative $K = 50$ µM:

- At [ADP] = 10 µM, $v = 0.17\,V_{max}$.
- At [ADP] = 50 µM, $v = 0.50\,V_{max}$.
- At [ADP] = 200 µM, $v = 0.80\,V_{max}$.

A 5× rise in ADP gives roughly a 3× rise in flux. The next 4× in ADP gains only 1.6× more, because capacity ($V_{max}$) takes over.

There is also a thermodynamic nudge. With ΔG = ΔG°′ + RT ln Q, doubling [ADP] raises Q (the cell's [ADP][Pi]/[ATP]) 2×, which makes ATP synthesis cheaper by RT ln 2 ≈ 1.8 kJ/mol at body temperature. Both effects push the same way.

#### Why Δp acts as back-pressure

Moving charge across a voltage costs $zF\Delta\psi$ (ch05.it03), and with $F \approx 96.5$ kJ V⁻¹ mol⁻¹:

- At Δp = 0.20 V, each H⁺ is worth about 19.3 kJ/mol.
- Synthase passes about 2.7 H⁺ per ATP, so 2.7 × 19.3 ≈ 52 kJ/mol.

That is right at the cell's ATP requirement (50–60 kJ/mol). So Δp can sag only a little, and a high Δp makes every proton the chain pumps costlier. This is the back-pressure behind respiratory control.

#### Why demand travels upstream

In a recycling loop, the stage that regenerates the carrier sets the maximum pace for the stage before it. The cycle's dehydrogenases cannot run faster than the chain returns NAD⁺. GAPDH cannot run faster than the cell regenerates NAD⁺. So the chain's pace sets the cycle's pace, and demand reaches the chain through Δp and ADP.

> [!question] Misconception 1 — Predict  
> Isolated mitochondria sit in a flask with plentiful fuel and O₂, and O₂ uptake is slow. You add ADP. **Predict:** what happens to O₂ uptake, and what happens when all the ADP has been converted to ATP? Does supply explain the pattern?

> [!check]- Answer & Why  
> **Refute.** O₂ uptake jumps several-fold, then returns to slow once the ADP is gone. Fuel and O₂ never changed:
>
| Condition | Fuel and O₂ | ADP | O₂ uptake | NADH:NAD⁺ |
| --- | --- | --- | --- | --- |
| Fuel + O₂, no ADP | Plentiful | ~0 | Slow | High |
| Add ADP | Same | Plentiful | Fast | Lower |
| ADP used up | Same | ~0 | Slow | High |
>
> **Repair.** Flux is set by demand, read through the pools, until capacity or supply runs out. "Supply sets flux" holds only when a pool is exhausted, as at dim light or with no fuel.

> [!question] Misconception 2 — Predict  
> Glucose-fed cells with plenty of O₂ are given rotenone, which blocks Complex I. Glycolysis occurs in the cytosol and has no Complex I. **Predict:** does glycolysis change?

> [!check]- Answer & Why  
> **Refute.** It changes a lot.
>
> - Complex I cannot oxidize NADH, so NADH:NAD⁺ rises and the cycle and PDH are braked by their own product.
> - ATP production falls, so ADP and AMP rise and PFK-1 is activated.
> - NAD⁺ regeneration is also limited, so the cell leans on fermentation to regenerate it. Lactate and glucose use both rise.
>
> **Repair.** Glycolysis, the cycle and the chain are coupled through NADH:NAD⁺ and ATP:ADP, so a block in one shifts flux in all.

#### Boundary conditions

- **Well-mixed compartments.** Real cells have separate cytosolic and matrix pools linked by shuttles.
- **Capacity ceilings.** In a hard sprint, demand exceeds mitochondrial capacity, ADP and AMP keep rising, and glycolysis outruns the cycle and makes lactate.
- **Omitted control layers.** Hormones and gene expression also tune the pathways and are outside this model.

### Contrasting Cases

| Case | Where it enters | Pool readings | Flux outcome | Why |
| --- | --- | --- | --- | --- |
| **A. Harder work** | ATP:ADP | ATP:ADP ≈ steady, Δp slightly lower, NADH:NAD⁺ lower | O₂ and glycolysis up | Demand pulls through the cascade |
| **B. DNP uncoupler** | Δp | ATP:ADP down, Δp down, NADH:NAD⁺ down | O₂ and fuel burn up, ATP down, heat up | The leak drains Δp, so the chain runs free |
| **C. Bright light, closed stomata** | Stromal ADP and NADP⁺ shortage | NADPH:NADP⁺ and ATP:ADP up, ΔpH up | Light-reaction flux down | Calvin demand falls, so the pools fill |
| **Non-example: test tube with clamped pools** | None | ATP and NAD⁺ held constant by an added regenerating system | Enzyme runs at capacity | With pools clamped there is no feedback, and supply alone appears to set flux |

The non-example explains why isolated-enzyme experiments mislead: they remove exactly the coupling this unit is about.

### Exit Check (Unassisted Production)

> [!question] Q1 — Mechanism recall  
> Starting from "ATP use rises," list in order which pool is read at each link of the cascade and by which machine. State which way matter flows and which way the signal travels.

> [!check]- Answer & Why  
> ADP rise is read by **ATP synthase** → Δp sag is read by the **chain** (less back-pressure) → NADH:NAD⁺ fall is read by the **cycle dehydrogenases and PDH** → low NAD⁺ demand and high AMP/ADP are read by **GAPDH and PFK-1** in glycolysis. Carbon and electrons flow glucose → pyruvate → cycle → chain → O₂. The signal travels the opposite way, because each upstream stage is limited by how fast the next stage recycles its carrier.

> [!question] Q2 — Discrimination  
> Match each observation set to one of: cyanide (Complex IV), oligomycin (ATP synthase), DNP, or ordinary harder work.
>
> - **P:** O₂ uptake ↑↑, ATP:ADP ↓, Δp ↓↓, NADH:NAD⁺ ↓, temperature ↑
> - **Q:** O₂ uptake ↓, Δp ↑, NADH:NAD⁺ ↑, ATP:ADP ↓, lactate ↑
> - **R:** O₂ uptake ↓, Δp ↓, NADH:NAD⁺ ↑, ATP:ADP ↓, lactate ↑
> - **S:** O₂ uptake ↑, Δp slightly ↓, NADH:NAD⁺ slightly ↓, ATP:ADP ≈ unchanged

> [!check]- Answer & Why  
> **P = DNP**, **Q = oligomycin**, **R = cyanide**, **S = harder work.** Q and R both slow respiration and raise NADH:NAD⁺, so the discriminating pool is Δp. Oligomycin blocks proton return, so Δp climbs and brakes the chain. Cyanide stops electron flow and pumping, so Δp decays. DNP is the only one where O₂ use rises while ATP falls.

> [!question] Q3 — Novel transfer  
> On a hot noon, a leaf in bright light closes its stomata. Predict the direction of change for: CO₂ at Rubisco, Calvin cycle rate, NADPH:NADP⁺, stromal ATP:ADP, thylakoid ΔpH, and light-reaction electron flow. Which side limits?

> [!check]- Answer & Why  
> CO₂ at Rubisco falls (and photorespiration rises, per ch08.it05), so Calvin cycle rate falls. Less ATP and NADPH are spent, so ADP and NADP⁺ are regenerated more slowly. NADPH:NADP⁺ and ATP:ADP rise. Synthase slows, so lumen H⁺ builds and ΔpH rises. High ΔpH adds back-pressure and electron flow falls even though photons are plentiful. The **demand side** limits. Photorespiration itself consumes some ATP and NADPH, so demand falls less than CO₂ fixation alone suggests.

> [!question] Q4 — Spiral link (ch00.it06, ch05.it05)  
> A neuron is given ouabain, which blocks the Na⁺/K⁺ pump (ch05.it05). Predict what happens to the neuron's ATP use, O₂ uptake and NADH:NAD⁺ in the first moments. Why can the ATP level barely move while O₂ uptake changes substantially (ch00.it06)?

> [!check]- Answer & Why  
> The pump was a large consumer of ATP, so ATP use falls, ADP falls, synthase slows, Δp rises, the chain slows, **O₂ uptake falls and NADH:NAD⁺ rises**. This is the same cascade as Q1, with opposite sign. The ATP pool is a leaky bucket at steady state (ch00.it06): level is constant when inflow equals outflow, and inflow tracks outflow through the ADP signal, so flux changes while level hardly does. Later effects (gradient run-down, depolarization, swelling) are outside the pool-level model.

### Retention Anchors

- **Primitives.** Pool (conserved total, variable ratio); ratio as signal; capacity ($V_{max}$); supply-limited versus demand-limited.
- **Causal edges.** ADP up → synthase faster → Δp down → chain faster → NADH:NAD⁺ down → cycle and glycolysis faster. Matter flows downstream; the signal travels upstream.
- **Reading the pools.** Reduced carriers plus high ATP:ADP plus high Δp means demand-limited. Oxidized carriers plus low ATP:ADP plus low Δp means supply-limited.
- **Light as supply.** The light-reaction pools (NADPH:NADP⁺, stromal ATP:ADP, ΔpH) are read by the same logic, and the plateau of the light curve is set by the demand side.
- **Role swap.** In the light, water plus photons supply electrons and Δp; at night, stored sugar through mitochondria does.
- **Refuted.** "Supply alone sets flux" (demand sets it through ADP and carrier ratios as much as supply does). "The pathways are independent machines" (a block anywhere shifts flux everywhere).
- **Boundary.** Well-mixed compartments; no hormonal or gene-expression control; capacity ceilings override demand.
- **Next.** The next unit (ch08.it07) turns these habits into one repeatable prediction method.
