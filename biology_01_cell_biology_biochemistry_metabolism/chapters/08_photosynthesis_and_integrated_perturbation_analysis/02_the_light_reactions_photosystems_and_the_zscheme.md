## The Light Reactions: Photosystems and the Z-Scheme

### Advance Organizer

**Where this fits.** In ch08.it01 you saw that photosynthesis runs respiration's redox in reverse: water is oxidized to O₂ and CO₂ is reduced to sugar, which is uphill, so light pays the bill. You also saw that a photon lifts a chlorophyll electron to a high-energy state. In ch07.it04 you saw an electron transport chain as a redox ladder, with electrons falling from carrier to carrier while some of each fall's free energy pumps protons across a sealed membrane.

**The problem this unit solves.** Between "a photon excites an electron" and "NADPH and O₂ come out" there is a whole route. Here you trace it as a state machine: what carries the electron, where it is boosted, where it falls, where water is split, and where protons pile up.

**Terms we will use (pre-trained here).**

- **Thylakoid lumen:** the sealed inner space of the thylakoid membrane sacs. This is where protons will accumulate.
- **Stroma:** the fluid outside the thylakoids, where NADPH is made.
- **Photosystem:** a membrane protein complex with antenna pigments plus a **reaction center**, the special chlorophyll pair that actually releases the excited electron.
- **P680 and P700:** the names of the two reaction-center chlorophylls, after the wavelength (nm) each absorbs best.
- **PQ (plastoquinone):** a small, mobile, membrane-dissolved electron carrier, the chloroplast cousin of ubiquinone.
- **Plastocyanin (PC):** a small copper protein that shuttles electrons in the lumen, the cousin of cytochrome c.
- **Ferredoxin (Fd):** a small iron–sulfur protein that carries one electron at a time.

**Scope.** This unit covers only the electron route (linear flow). Turning the proton gradient into ATP is the next unit (ch08.it03).

---

> [!question] Entry Prediction  
> Water's reduction potential is about +0.82 V and NADP⁺/NADPH's is about −0.32 V. Electrons normally flow toward the more positive $E^{\circ\prime}$, so moving them from water to NADP⁺ is uphill. Commit to a guess: (1) How many photon "boosts" does an electron receive on its way from water to NADPH? (2) Between boosts, does the electron sit still, climb further, or fall?

> [!check]- Answer & Why  
> **Two boosts, with a fall in between.** The electron is lifted by a photon at Photosystem II (PSII), then falls down a carrier chain, then is lifted again at Photosystem I (PSI), and then reaches NADP⁺. The fall between lifts matters because it is where free energy is harvested to pump protons, just as in Complex III. A learner who guessed "one boost" is not foolish: the energetics of one 680 nm photon (about 1.8 eV) are close to enough on paper. Nature uses two reaction centers anyway, each tuned for a different job, as the next sections show.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a two-stage lift with a slide between

Picture a ball sitting in a valley (water). You want to put it on a distant hilltop (NADPH). A single machine that does everything is hard to build, so you use two lifts with a slide between them.

1. **Lift 1** raises the ball high.
2. **The slide** lets the ball roll down partway, and a turbine on the slide extracts work from the fall. This is the proton pumping.
3. **Lift 2** raises the ball higher still, above the hilltop, so it can be rolled onto the hill.

Where the analogy breaks: electrons do not roll through open space. They hop between fixed carriers by tunneling, and each hop has a specific partner. The analogy also hides that there is one ball per electron, handled in series rather than in parallel.

#### Representational: the carriers and their potentials

All values are approximate midpoint potentials. Real values shift with conditions, and the exact numbers vary slightly between sources.

| Order | Carrier / event | Approx. $E^{\circ\prime}$ (V) | What happens |
| --- | --- | --- | --- |
| 1 | $\text{O}_2/\text{H}_2\text{O}$ | +0.82 | Electron source: water is oxidized |
| 2 | P680 (ground state) | about +1.1 | So oxidizing that it pulls electrons out of water |
| 3 | P680* (excited) | about −0.8 | After photon 1, a strong reductant |
| 4 | PQ | about 0 | First mobile carrier (receives the electron) |
| 5 | Cytochrome b₆f | about +0.2 | Downhill step that pumps protons |
| 6 | Plastocyanin | about +0.37 | Carries the electron to PSI |
| 7 | P700 (ground state) | about +0.45 | Waits for an electron |
| 8 | P700* (excited) | about −1.3 | After photon 2, a very strong reductant |
| 9 | Ferredoxin | about −0.43 | Carries the electron toward NADP⁺ |
| 10 | $\text{NADP}^+/\text{NADPH}$ | −0.32 | Final acceptor (an enzyme named ferredoxin–NADP⁺ reductase, FNR, passes the electrons on) |

The diagram plots electron energy against position, with energy falling as you go down the page.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 780 500" role="img" aria-labelledby="zt" style="max-width:100%;height:auto;font-family:sans-serif;font-size:12px;color:inherit">  
<title id="zt">Z-scheme: electron energy versus carrier, two photon boosts with a downhill chain between (svg_diagram)</title>  
<line x1="60" y1="30" x2="60" y2="400" stroke="currentColor" />  
<line x1="56" y1="92" x2="64" y2="92" stroke="currentColor" /><text x="52" y="96" text-anchor="end" fill="currentColor">-1.0</text>  
<line x1="56" y1="157" x2="64" y2="157" stroke="currentColor" /><text x="52" y="161" text-anchor="end" fill="currentColor">-0.5</text>  
<line x1="56" y1="222" x2="64" y2="222" stroke="currentColor" /><text x="52" y="226" text-anchor="end" fill="currentColor">0</text>  
<line x1="56" y1="287" x2="64" y2="287" stroke="currentColor" /><text x="52" y="291" text-anchor="end" fill="currentColor">+0.5</text>  
<line x1="56" y1="352" x2="64" y2="352" stroke="currentColor" /><text x="52" y="356" text-anchor="end" fill="currentColor">+1.0</text>  
<text x="14" y="215" transform="rotate(-90 14 215)" text-anchor="middle" fill="currentColor">E°' (V): electrons fall as you go DOWN</text>  
<line x1="110" y1="329" x2="190" y2="365" stroke="currentColor" stroke-dasharray="4 3" />  
<line x1="190" y1="360" x2="190" y2="124" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="198" y="250" fill="currentColor">photon 1</text><text x="198" y="264" fill="currentColor">(uphill)</text>  
<polyline points="190,118 300,222 390,245 480,270 556,279" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<line x1="560" y1="276" x2="560" y2="59" stroke="currentColor" stroke-width="3" marker-end="url(#ah)" />  
<text x="568" y="230" fill="currentColor">photon 2</text><text x="568" y="244" fill="currentColor">(uphill)</text>  
<polyline points="560,53 650,166 724,179" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<circle cx="110" cy="329" r="5" fill="currentColor" /><circle cx="190" cy="365" r="5" fill="currentColor" /><circle cx="190" cy="118" r="5" fill="currentColor" />  
<circle cx="300" cy="222" r="5" fill="currentColor" /><circle cx="390" cy="245" r="5" fill="currentColor" /><circle cx="480" cy="270" r="5" fill="currentColor" />  
<circle cx="560" cy="281" r="5" fill="currentColor" /><circle cx="560" cy="53" r="5" fill="currentColor" /><circle cx="650" cy="166" r="5" fill="currentColor" /><circle cx="730" cy="180" r="5" fill="currentColor" />  
<text x="62" y="318" fill="currentColor">H2O +0.82</text>  
<text x="182" y="382" text-anchor="end" fill="currentColor">P680 +1.1</text>  
<text x="182" y="114" text-anchor="end" fill="currentColor">P680* -0.8</text>  
<text x="300" y="242" text-anchor="middle" fill="currentColor">PQ ~0</text>  
<text x="390" y="264" text-anchor="middle" fill="currentColor">b6f</text>  
<text x="480" y="290" text-anchor="middle" fill="currentColor">plastocyanin</text>  
<text x="560" y="312" text-anchor="middle" fill="currentColor">P700 +0.45</text>  
<text x="552" y="48" text-anchor="end" fill="currentColor">P700* -1.3</text>  
<text x="650" y="188" text-anchor="middle" fill="currentColor">Fd -0.43</text>  
<text x="775" y="205" text-anchor="end" fill="currentColor">NADPH -0.32</text>  
<circle cx="88" cy="338" r="9" fill="none" stroke="currentColor" /><text x="88" y="342" text-anchor="middle" fill="currentColor">A</text>  
<circle cx="345" cy="223" r="9" fill="none" stroke="currentColor" /><text x="345" y="227" text-anchor="middle" fill="currentColor">B</text>  
<circle cx="700" cy="200" r="9" fill="none" stroke="currentColor" /><text x="700" y="204" text-anchor="middle" fill="currentColor">C</text>  
<circle cx="245" cy="163" r="9" fill="none" stroke="currentColor" /><text x="245" y="167" text-anchor="middle" fill="currentColor">D</text>  
<text x="70" y="425" fill="currentColor">A: water splits (PSII oxygen-evolving complex): O2 released, H+ left in the lumen.</text>  
<text x="70" y="443" fill="currentColor">B: downhill b6f segment: protons moved into the lumen (the slide's turbine).</text>  
<text x="70" y="461" fill="currentColor">C: ferredoxin reaches NADP+: electron pair ends up on NADPH (stroma side).</text>  
<text x="70" y="479" fill="currentColor">D: DCMU blocks the first leg of the slide, PSII to PQ. A block at B stops b6f.</text>  
</svg>

---

#### Abstract invariant

> **Z-scheme rule.** In linear flow, each electron passes through *both* photosystems in series. It receives two photon boosts (uphill) and one downhill stretch between them. Water is the electron source, NADP⁺ is the electron sink, and protons are deposited in the lumen from two places: water splitting and the b₆f stretch.

#### Worked Example 1: the energy ledger for one NADPH

**Step 1: the electron's energy gap.** Electrons go from water (+0.82 V) to NADP⁺ (−0.32 V):

$$
\Delta E = E_{\text{acceptor}} - E_{\text{donor}} = (-0.32) - (+0.82) = -1.14\ \text{V}
$$

**Step 2: convert voltage to free energy.** NADPH carries 2 electrons (n = 2). Using $\Delta G^{\circ\prime} = -nF\Delta E$:

$$
\Delta G^{\circ\prime} = -(2)(96.5\ \text{kJ V}^{-1}\text{mol}^{-1})(-1.14\ \text{V}) \approx +220\ \text{kJ/mol}
$$

This is positive, so the step is uphill. Something has to pay 220 kJ per mole of NADPH.

**Step 3: photon energy.** One mole of 680 nm photons carries about $119{,}600 / 680 \approx 176$ kJ (using $hcN_A \approx 119{,}600$ kJ·nm/mol). Two electrons each need two photons, so four photons are absorbed per NADPH, about 700 kJ.

**Step 4: interpret.** $220/700 \approx 31\%$ of the absorbed energy ends up as NADPH redox energy. The rest is not "wasted" in a simple way: part is stored in the proton gradient (stage B), and part is lost as heat. This used the biochemical standard state ($\Delta G^{\circ\prime}$), not the actual cell, so treat 31% as a rough landmark.

---

#### Faded Example 1 (you do the last steps)

> [!question] Faded 1: the slide's energy  
> Electrons fall from PQ (about 0 V) to plastocyanin (about +0.37 V), passing through b₆f. (a) Compute the free energy released per mole of electrons. (b) Is this enough to be "downhill" so that part of it can be spent pumping protons?

> [!check]- Answer & Why  
> **(a)** One electron: $\Delta E = (+0.37) - (0) = +0.37$ V, so $\Delta G^{\circ\prime} = -(1)(96.5)(+0.37) \approx -36$ kJ per mole of electrons. **(b)** Yes. A negative $\Delta G$ means this segment is downhill. It is the same logic as Complex III in ch07.it04: the fall pays for pumping protons, and whatever energy is not used as proton work becomes heat. No photon is absorbed in this stage. The photon energy was already placed in the electron at the previous lift.

#### Faded Example 2 (more of the work is yours)

> [!question] Faded 2: counting electrons and photons for O₂  
> Water splitting is $2\,\text{H}_2\text{O} \rightarrow \text{O}_2 + 4\,\text{H}^+ + 4\,e^-$. (a) How many electrons pass through the chain per O₂? (b) How many photons are absorbed (count both photosystems)? (c) How many NADPH can those electrons make?

> [!check]- Answer & Why  
> **(a)** 4 electrons, because the equation releases 4. **(b)** Each electron receives two boosts, one at PSII and one at PSI, so 4 × 2 = **8 photons per O₂**. **(c)** NADPH carries 2 electrons, so 4 electrons make **2 NADPH**. The balance says "8 photons per O₂ and 2 NADPH" because the two photosystems work in series on the *same* electrons, not as separate lines. This also hints at the series-versus-parallel misconception addressed below.

---

### First-Principles Mechanism & Misconceptions

#### Photosystem II: boost, then refill from water

Think of PSII as a three-state machine for the reaction-center chlorophyll:

1. **Ground state (P680):** waiting, with an electron in place.
2. **Excited state (P680*):** a photon (funneled in by antenna pigments) has lifted an electron. P680* is a very strong reductant, so it hands the electron to a nearby acceptor, and from there to plastoquinone (PQ). PQ picks up protons from the stroma side as it is reduced.
3. **Oxidized state (P680⁺):** the chlorophyll has lost an electron and is now a very strong oxidant, around +1.1 V. It is strong enough to pull electrons from water, which is the only reason water can serve as the electron source.

The **oxygen-evolving complex (OEC)** is a metal cluster (manganese and calcium) that sits on the lumen side. It collects four oxidizing "hits" from four successive P680⁺ events and then, in one concerted release, oxidizes two water molecules to O₂ and 4 H⁺. Splitting water one electron at a time would produce dangerous partial intermediates, so the cluster waits until it holds four oxidizing equivalents.

**Consequence:** the 4 H⁺ from water are released *inside* the lumen, so water splitting alone deposits protons there.

#### Cytochrome b₆f and plastocyanin: the downhill chain

PQ is lipid-soluble and diffuses within the membrane to the **cytochrome b₆f complex**. This is the chloroplast analog of Complex III. It passes electrons on to plastocyanin and uses part of the free energy released to move protons into the lumen. Counting the protons PQ carries across plus those moved by the b₆f cycle, about 2 H⁺ enter the lumen per electron passing b₆f.

Adding the water-splitting protons (about 1 H⁺ per electron), roughly 3 H⁺ per electron accumulate in the lumen, or about 6 per NADPH. These counts are approximate, and the details of how the proton gradient is used come in the next unit.

Plastocyanin diffuses in the lumen and delivers one electron at a time to PSI.

#### Photosystem I: second boost, then NADPH

PSI's reaction center (P700) is oxidized and waiting for an electron from plastocyanin. A second photon excites it to P700*, a very strong reductant at about −1.3 V. The electron then falls to ferredoxin (about −0.43 V) and on to NADP⁺ via the enzyme FNR. NADPH is released into the stroma, where the carbon-fixing reactions will later use it.

**Boundary conditions (when the picture changes).**

- **Linear flow is the baseline.** There is also **cyclic flow**, in which PSI's electrons loop back into the chain instead of reaching NADP⁺ and PSII is bypassed. In that mode no O₂ forms and no net NADPH forms. Every prediction in this unit assumes linear flow. The role of cyclic flow is a later topic.
- **The potentials are approximate midpoint values** at standard state. Actual conditions shift them.

---

#### Misconception 1: "Light makes ATP directly"

> [!question] Predict  
> A student claims: "A photon is absorbed, and its energy is stored straight away in ATP." Without looking at the model, where does a photon's energy sit one instant after it is absorbed? Where might ATP come into the story?

> [!check]- Refute & Repair  
> **Refute.** The photon's energy is captured in the *excited electron* (P680* or P700*). No bond between phosphate and ADP is involved at that moment. Part of the electron's energy then goes into NADPH's redox state, and part pays for proton pumping into the lumen.
>
> **Repair.** ATP forms *after* the light reactions' electron steps, from the proton gradient, through a separate machine (ch08.it03). This mirrors mitochondria: the chain and ATP synthase are linked *only* by the gradient. A diagnostic test supports it: an uncoupler (a molecule that carries protons back across the membrane) lowers ATP production even in bright light, which would not happen if light made ATP directly.

#### Misconception 2: "Photosystems I and II are parallel independent chains"

> [!question] Predict  
> If PSI and PSII were two independent parallel chains, what would happen to NADPH production if PSII were completely blocked? Then think about what the water-splitting stoichiometry (4 electrons per O₂, which reach NADP⁺) implies.

> [!check]- Refute & Repair  
> **Refute.** In independent parallel chains, blocking PSII would leave PSI making NADPH from its own electron supply. In reality, the electron that ends on NADPH was originally taken from water by PSII, passed through PQ, b₆f and plastocyanin, and only then reached PSI. PSI has no second electron source of its own. So blocking PSII starves PSI of electrons, and NADPH falls.
>
> **Repair.** Think of one wire with two lifts. Each electron crosses both photosystems once, in series. The bottleneck rule from earlier units applies: the slowest stage sets throughput, and the stage before it piles up.

---

### Contrasting Cases

Three perturbations of the same linear route, and one that falls outside the model. Remember the crossover rule: block step *k*, and the carriers before it become more reduced while those after it become more oxidized.

| Case | Where it acts | O₂ | NADPH | PQ pool | P700 / plastocyanin | Why |
| --- | --- | --- | --- | --- | --- | --- |
| **DCMU** (herbicide that blocks PQ reduction at PSII) | PSII → PQ | falls (PSII stuck; no refilling from water) | falls (PSI gets no electrons) | **oxidized** (no electrons arriving) | oxidized | Electrons cannot leave PSII, so everything downstream is starved |
| **Block b₆f** | PQ → plastocyanin | falls (PQ pool fills, PSII stalls) | falls (PSI starved) | **reduced** (backs up) | oxidized | Electrons pile up before the block; proton pumping at b₆f stops |
| **Block FNR / no NADP⁺** (e.g., acceptor pool fully reduced) | Fd → NADP⁺ | falls (everything backs up) | falls | **reduced** | **reduced** (electrons pile up behind it) | The terminal acceptor is unavailable, like cutting off O₂ in the mitochondrial chain |
| **Non-example: bright light on a leaf with PSII intact but darkness at PSI** (no photon 2) | PSI excitation | falls | falls | **reduced** | oxidized | Not a "block," but the same crossover logic: electrons wait for the second lift |

**Discrimination key.** The redox state of the PQ pool separates DCMU from b₆f block: *oxidized pool = something upstream (PSII) is blocked; reduced pool = something downstream is blocked.*

**Boundary reminder.** These predictions assume linear flow. Cyclic flow around PSI may continue under a PSII block and could still pump some protons, so a blocked PSII does not mean zero proton pumping in every real leaf.

**Connection to respiration.** A b₆f block is the same logic as antimycin A at Complex III: carriers upstream become reduced, carriers downstream become oxidized, flux falls, and proton pumping at that complex stops.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking, describe the linear light-reactions route as a Z-scheme: name the two uphill steps and the downhill chain between them, and say where (a) water splits, (b) protons enter the lumen, and (c) NADPH forms.

> [!check]- Answer & Why  
> Electrons start in water, go to P680⁺ at PSII, and are boosted by photon 1 to P680*. They then fall to PQ, through b₆f, and on to plastocyanin, and reach P700 at PSI. Photon 2 boosts them to P700*, and they fall to ferredoxin and FNR, and end on NADP⁺ → NADPH. **(a)** Water splits at PSII's oxygen-evolving complex, on the lumen side, releasing O₂ and 4 H⁺ per 4 electrons. **(b)** Protons enter the lumen at the OEC and at b₆f (about 3 H⁺ per electron in total). **(c)** NADPH forms in the stroma, at the end of the chain. The uphill steps are the two photon boosts, and the downhill stretch between them is where proton work is extracted.

> [!question] 2. Discrimination  
> Two unlabeled inhibitors are added to illuminated chloroplasts. Inhibitor X: O₂ and NADPH both fall, and the PQ pool becomes mostly **oxidized**. Inhibitor Y: O₂ and NADPH both fall, and the PQ pool becomes mostly **reduced**, while P700 is mostly oxidized. Where does each act (PSII → PQ, or b₆f)?

> [!check]- Answer & Why  
> **X acts at PSII → PQ (DCMU-like), and Y acts at b₆f.** With X, electrons stop *entering* the chain, so the downstream pool drains and becomes oxidized. With Y, electrons keep entering the PQ pool but cannot leave, so it becomes reduced, while P700 and plastocyanin downstream are drained of electrons and become oxidized. This is the crossover rule: upstream of a block piles up (reduced), downstream empties (oxidized).

> [!question] 3. Novel transfer  
> A new herbicide blocks FNR, the enzyme that passes electrons from ferredoxin to NADP⁺. Predict what happens to (a) the redox state of ferredoxin and of the PQ pool, (b) O₂ evolution, and (c) NADPH.

> [!check]- Answer & Why  
> **(a)** Electrons arrive at ferredoxin but cannot leave, so ferredoxin becomes more reduced. The backup then reaches PSI's acceptors, and further upstream the PQ pool becomes reduced too. **(b)** O₂ evolution falls, because PSII's acceptors are full and it cannot offload electrons, so water cannot be refilled. **(c)** NADPH production falls toward zero because the enzyme that makes it is blocked. This is the same logic as "no terminal acceptor" in the mitochondrial chain: electrons that cannot leave the end of the line back up all the way along it.

> [!question] 4. Spiral link (ch07.it06)  
> In mitochondria, an uncoupler collapses the proton gradient, speeding respiration while ATP synthesis falls and heat rises. Apply the same reasoning to illuminated chloroplasts. If an uncoupler is added, predict the change in electron flow (and so O₂ evolution) and in ATP made. Does your answer support "light makes ATP directly"?

> [!check]- Answer & Why  
> Electron flow (and so O₂ evolution and NADPH) **speeds up**, because the proton gradient no longer pushes back against pumping at b₆f, which is the same relief respiratory control showed in mitochondria. ATP production **falls**, because ATP is made from the gradient and the gradient is gone. This does *not* support "light makes ATP directly." If it did, leaking protons would not reduce ATP, yet the electron route and the gradient are linked in the same way as the respiratory chain and its Δp.

---

### Retention Anchors

**Lean primitives**

- Photon → excited electron. The photon's energy is stored in the electron, not directly in ATP.
- Two reaction centers: PSII (very oxidizing ground state, ~+1.1 V) and PSI (very reducing excited state, ~−1.3 V).
- Linear route: H₂O → PSII → PQ → b₆f → plastocyanin → PSI → Fd → NADP⁺, with two photon boosts and one downhill stretch.
- Per O₂: 4 electrons, 8 photons, 2 NADPH, and about 12 H⁺ into the lumen (approximate).

**Causal edges**

- P680⁺ is a strong oxidant → the oxygen-evolving complex can pull electrons from water → O₂ and H⁺ in the lumen.
- Downhill fall through b₆f → free energy → protons pumped into the lumen.
- PSI boost → electron reaches ferredoxin → NADP⁺ becomes NADPH in the stroma.
- Block at step *k* → upstream carriers reduced, downstream carriers oxidized, flux falls to the new bottleneck.
- DCMU → PQ pool oxidized; b₆f block → PQ pool reduced.

**Refuted misconceptions**

- "Light makes ATP directly" is wrong: light makes a high-energy electron, and ATP forms later from the proton gradient.
- "PSI and PSII are parallel independent chains" is wrong: they act in series on the same electrons.

**Boundary**

- Linear flow is the baseline. Cyclic flow bypasses PSII, so these predictions assume linear flow.
