## Capstone: A Unified Perturbation-Prediction Method, Applied Unaided

### Advance Organizer

**Goal.** Given a disturbance you have never seen, predict what goes up, what goes down, in what order, and then test your own answer.

**Four words used throughout**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Perturbation** | any imposed change | a poison, a leaky membrane, lights off |
| **Pool** | the amount of a substance present in one compartment | cytosolic ATP |
| **Flux** | amount passing through per unit time | glucose used per second |
| **State variable** | anything that describes the system right now and can change | a pool, a gradient, the fraction of working enzyme |

**Prerequisite refreshers**

- **Shared pools:** pathways that never touch still affect each other through ATP/ADP, NADH/NAD⁺, NADPH/NADP⁺ and the proton-motive force $\Delta p$ (the energy stored in an H⁺ gradient across a membrane).
- **Respiratory control:** ADP supply sets proton return through ATP synthase, which affects $\Delta p$, electron flow and O₂ use.
- **Pump–leak:** ion gradients are a steady state in which ATP-driven pumping balances downhill leaks.
- **Inhibitor types:** noncompetitive and irreversible inhibitors lower $V_{max}$, while uncompetitive inhibitors lower both $V_{max}$ and apparent $K_m$.

**When the procedure applies.** Use it for metabolism and transport inside a cell, over times from milliseconds to about an hour or a few hours. It does not cover gene regulation, signaling or whole-organism effects.

```mermaid
flowchart TD
A["1. Inventory: pools, gradients, states"] --> B["2. Touch: what changes FIRST?"]
B --> C["3. Apply the local rule"]
C --> D["4. Propagate through shared pools and feedback"]
D --> E["5. Order by time scale"]
E --> F{"6. Do the checks pass?"}
F -- "No" --> C
F -- "Yes" --> G["Report chain, signs, times, limits"]
```

> [!question] Entry Prediction  
> Mitochondria have a carrier that swaps one ADP coming **in** for one ATP going **out** across the inner membrane. Compound X jams it completely.
>
> A student writes: "ATP synthesis stops. The electron transport chain was not touched, so O₂ use stays the same. Nothing else changes."
>
> Which parts are wrong, and why? Commit to an answer before opening.

> [!check]- Answer & Why  
> **O₂ use falls.** ATP synthase runs out of ADP inside the matrix, so protons stop returning through it. $\Delta p$ builds up and pushes back against the chain's proton pumps. Electron flow slows even though no chain protein was touched.
>
> **"Nothing else changes" is also wrong.** Cytosolic ATP and ADP, both NADH pools, glycolysis and lactate output all respond. The worked example below traces each link.

### Conceptual Why + Worked Example

#### Why a method works when a memorized list fails

There are endless possible compounds, but they can only act by changing a state variable. After that first change, the same physical rules take over. You do not need to know the compound's name, only **what it touches**.

| What is touched | Local rule (first consequence) |
| --- | --- |
| Enzyme or carrier, competitive blocker | apparent $K_m$ or $K_t$ rises; $V_{max}$ or $J_{max}$ unchanged |
| Enzyme or carrier, noncompetitive or irreversible | maximum rate falls |
| Enzyme, uncompetitive | $V_{max}$ and apparent $K_m$ both fall |
| Ion pump stopped | its gradient slowly runs down |
| Ion channel opened | membrane voltage moves toward that ion's Nernst potential |
| Membrane made leaky to H⁺ | $\Delta p$ falls; ATP synthesis falls; electron flow tends to speed up |
| Electron carrier step blocked | carriers before it become reduced (loaded), carriers after it oxidized (empty) |
| Light or fuel supply changed | input of electrons or carbon changes |

#### Why effects never stay local

Each pool has several users. Changing it changes all of them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 390" width="100%" role="img" aria-label="(svg_diagram) Shared pools connect cellular machines">  
<rect x="0" y="0" width="720" height="390" fill="`#ffffff`" />  
<text x="360" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="#111">(svg_diagram) Shared pools connect every machine</text>  
<text x="15" y="45" font-size="12" fill="#555">CYTOSOL</text>  
<line x1="10" y1="165" x2="710" y2="165" stroke="`#b7791f`" stroke-width="6" />  
<text x="15" y="155" font-size="12" fill="`#b7791f`">inner mitochondrial membrane</text>  
<text x="15" y="188" font-size="12" fill="#555">MATRIX</text>  
<g fill="`#e8f0fe`" stroke="#333">  
<rect x="40" y="60" width="160" height="46" rx="6" />  
<rect x="520" y="60" width="160" height="46" rx="6" />  
<rect x="520" y="212" width="160" height="46" rx="6" />  
<rect x="40" y="305" width="160" height="46" rx="6" />  
<rect x="520" y="305" width="160" height="46" rx="6" />  
</g>  
<g fill="`#e6f4ea`" stroke="#333">  
<ellipse cx="360" cy="83" rx="88" ry="27" />  
<ellipse cx="360" cy="235" rx="88" ry="27" />  
<ellipse cx="360" cy="328" rx="88" ry="27" />  
</g>  
<rect x="290" y="146" width="140" height="38" rx="6" fill="`#fde8e8`" stroke="`#c53030`" stroke-width="2" />  
<g font-size="13" text-anchor="middle" fill="#111">  
<text x="120" y="88">Glycolysis</text>  
<text x="600" y="88">Na⁺/K⁺ pump, work</text>  
<text x="360" y="88">cytosolic ATP/ADP</text>  
<text x="360" y="170">✕ exchanger (X)</text>  
<text x="360" y="240">matrix ATP/ADP</text>  
<text x="600" y="240">ATP synthase</text>  
<text x="120" y="333">Citric acid cycle</text>  
<text x="360" y="333">matrix NADH/NAD⁺</text>  
<text x="600" y="333">Electron chain</text>  
<text x="625" y="288">Δp</text>  
</g>  
<g stroke="#333" stroke-width="1.8" fill="none">  
<line x1="200" y1="83" x2="270" y2="83" marker-end="url(#ah)" />  
<line x1="448" y1="83" x2="518" y2="83" marker-end="url(#ah)" />  
<line x1="360" y1="111" x2="360" y2="144" marker-start="url(#ah)" marker-end="url(#ah)" />  
<line x1="360" y1="186" x2="360" y2="206" marker-start="url(#ah)" marker-end="url(#ah)" />  
<line x1="518" y1="235" x2="450" y2="235" marker-end="url(#ah)" />  
<line x1="200" y1="328" x2="270" y2="328" marker-end="url(#ah)" />  
<line x1="448" y1="328" x2="518" y2="328" marker-end="url(#ah)" />  
<line x1="600" y1="305" x2="600" y2="260" marker-end="url(#ah)" />  
</g>  
</svg>

#### Four propagation rules

1. **Crossover:** at a newly slowed step, material before it piles up and material after it runs low.
2. **Carrier shift:** if electrons cannot leave, NADH rises and NAD⁺ falls, stalling every step that needs NAD⁺.
3. **Gradient run-down:** if a gradient is used or leaks faster than it is rebuilt, it shrinks.
4. **Feedback:** changed levels of ATP, ADP, AMP, NADH or citrate speed up or slow down control enzymes.

Then order the links by speed:

| Tier | Rough time | Typical changes |
| --- | --- | --- |
| Fast | under a second to seconds | binding, $\Delta p$, membrane voltage when a channel opens |
| Middle | seconds to minutes | ATP, NADH, pathway intermediates, feedback, flux |
| Slow | minutes to hours | Na⁺/K⁺ gradient run-down, product build-up, cell volume |

#### Three checks before you believe yourself

- **Conservation:** carbon atoms, electrons and charge cannot appear or vanish.
- **Thermodynamic ceiling:** an energy source cannot drive an uphill process that costs more than the source supplies.
- **Model limits:** state the cell type, the conditions and the time window you assumed.

#### Worked example: Compound X

**Setup.** An animal cell at steady state, with plenty of glucose and O₂. Compound X grips the ADP/ATP exchanger so tightly that extra ADP cannot displace it. The plant toxin carboxyatractyloside behaves this way.

**Step 1, Inventory.** ATP/ADP and NADH/NAD⁺ (each tracked **separately** in cytosol and matrix), $\Delta p$, Na⁺/K⁺ gradients, pyruvate, lactate, and the fraction of working exchangers.  
*Why separately?* A membrane divides them, so they can move in opposite directions.

**Step 2, Touch.** The fraction of working exchangers falls.  
*Why start here?* This is the only thing the compound changes directly.

**Step 3, Local rule.** The blocker cannot be outcompeted, so it acts like removing carriers: $J_{max}$ falls. A weak competitor would instead have raised $K_t$, and more ADP could have overcome it.

**Step 4, Propagate and Step 5, Time-order.**

| # | Change | Because | Time |
| --- | --- | --- | --- |
| 1 | matrix ADP ↓, matrix ATP ↑; cytosolic ATP ↓, ADP ↑ | swapping has stopped | seconds |
| 2 | ATP synthase flux ↓, so $\Delta p$ ↑ | no ADP to phosphorylate; protons stop returning | seconds |
| 3 | electron flow ↓, O₂ use ↓ (not zero) | back-pressure on pumps; some H⁺ still leaks back | seconds |
| 4 | matrix NADH ↑, NAD⁺ ↓ | electrons cannot leave quickly | seconds |
| 5 | pyruvate dehydrogenase and cycle flux ↓, CO₂ ↓ | NAD⁺ shortage plus NADH and ATP inhibition | seconds to minutes |
| 6 | glycolytic flux ↑ | ADP and AMP activate PFK-1 (phosphofructokinase-1, the main glycolysis control enzyme) | seconds to minutes |
| 7 | lactate ↑ | NADH shuttles into the mitochondrion back up, so pyruvate takes the electrons | minutes |
| 8 | *if supply stays below demand:* pump slows, cell Na⁺ ↑, K⁺ ↓, depolarization, swelling | ATP is too scarce to offset leaks | minutes to hours |

**A conflicting signal.** Citrate may also rise and leave the mitochondrion, and citrate *inhibits* PFK-1. When two inputs oppose each other, signs alone cannot decide. [Inference] The energy shortage usually dominates, so glycolysis speeds up.

**Step 6, Check.**

- **Carbon:** the extra glucose (6 C) leaves mainly as 2 lactate (2 × 3 C). ✔
- **Electrons:** the 2 cytosolic NADH made per glucose are used to make those 2 lactate. O₂ use is therefore free to fall. ✔
- **Ceiling on $\Delta p$:** NADH to O₂ spans $0.82-(-0.32)=1.14$ V, and each NADH pumps about 10 H⁺. Using these standard values as an estimate:

$$
\Delta p_{max}\approx\frac{2\times 1.14}{10}\approx 0.23\ \text{V}
$$

So $\Delta p$ can rise from its working value, but not without limit. ✔

- **ATP supply:** fermentation gives 2 ATP per glucose instead of about 30. Matching the old output would need about 15 times more glucose. Link 8 therefore depends on the cell's glycolytic capacity and ATP demand.

### Faded Example

**Setup.** A leaf cell in bright light receives a high dose of the herbicide **DCMU**. It sits in the site on Photosystem II (PSII) where plastoquinone, a mobile electron carrier, normally picks up electrons.

**Given**

- **Inventory:** plastoquinone redox state, NADPH/NADP⁺, ATP, thylakoid $\Delta p$, and the Calvin cycle pools RuBP (5-carbon CO₂ acceptor), 3PG (3-phosphoglycerate) and G3P (the 3-carbon sugar product).
- **Touch and local rule:** electron exit from PSII is blocked, so this is an electron carrier step block.

> [!question] Fill in the blanks
>
> 1. O₂ release: ___
> 2. Plastoquinone pool becomes mostly ___ (reduced or oxidized)
> 3. NADPH: ___
> 4. Cyclic flow around Photosystem I (PSI) can still ___, so ATP ___
> 5. Over the next seconds: 3PG ___, G3P ___, RuBP ___
> 6. Give one electron-conservation check.

> [!check]- Answer & Why
>
> 1. **O₂ release falls toward zero.** PSII cannot unload its electrons, so it cannot accept new ones from water.
> 2. **Oxidized.** It is *after* the block: it keeps giving electrons onward but receives none from PSII.
> 3. **NADPH falls.** Linear electron flow is its supply.
> 4. Cyclic flow can still **pump protons**, so ATP **falls less than NADPH, and need not reach zero**. [Inference] In a real leaf, a full block may also leave too few electrons circulating for strong cyclic flow.
> 5. **3PG rises at first, G3P falls, RuBP falls.** Rubisco (the CO₂-fixing enzyme) keeps turning RuBP into 3PG while RuBP lasts. Reducing 3PG needs NADPH, so G3P is not made and RuBP cannot be rebuilt.
> 6. Fixing 3 CO₂ needs 6 NADPH, which is 12 electrons. With no electrons coming from water, sustained net G3P output must be zero.

### Boundary Conditions & Failure Modes

| Failure | Why the prediction breaks | What to do |
| --- | --- | --- |
| Hours have passed | cells change which proteins they make | stop at the time limit; flag gene regulation as outside the model |
| Compound has several targets | one touch point misses other chains | run a chain for each, then look for conflicts |
| Two opposing inputs | signs cannot reveal which is larger | say "ambiguous" and name the measurement that would decide |
| Flux confused with level | a pool can stay flat while turnover changes greatly | state flux and concentration separately |
| Compartments merged | matrix and cytosolic ATP can move in opposite directions | label every pool with its location |
| Wrong cell type | no mitochondria means no respiratory control | list the machinery before starting |
| Severe damage or cell death | membranes rupture, so compartments no longer exist | the steady-state reasoning no longer applies |

### Exit Check (Unassisted Problem & Transfer)

Work on paper with no notes. For each, write a chain with signs, rough times, two checks and one stated limit.

> [!question] Problem A: the shortcut compound  
> A simplified animal cell has **no mitochondria**. It turns glucose into lactate and spends much of its ATP on the Na⁺/K⁺ pump.
>
> Compound Y acts only at the GAPDH step (glyceraldehyde-3-phosphate dehydrogenase). It lets water take the place of the incoming phosphate. NADH is still made, but the product is 3-phosphoglycerate directly, skipping 1,3-bisphosphoglycerate.
>
> Predict ATP yield, glycolytic flux over time, lactate, ion gradients and cell volume.

> [!check]- Answer & Why  
> **Touch:** no enzyme is slowed. What changes is the **ATP captured per glucose**, because the first ATP-making step is skipped.
>
> **Ledger:** 2 ATP spent, 0 made at the skipped step, 2 made by pyruvate kinase. Net yield is **0**.
>
| Change | Time |
| --- | --- |
| net ATP yield 2 → 0; ATP ↓, ADP and AMP ↑ | seconds to minutes |
| PFK-1 activated, so glucose use and lactate ↑ at first | seconds to minutes |
| ATP keeps falling because faster flux earns nothing | minutes |
| hexokinase and PFK-1 run short of ATP, so flux and lactate output **collapse** | minutes or later |
| pump ↓; cell Na⁺ ↑, K⁺ ↓ | gradients run down over minutes to hours |
| net solute gain and water entry, so the cell swells | hours |
>
> **Checks.** Carbon: 6 C becomes 2 lactate. Electrons: 2 NADH made and 2 used, so NAD⁺ is not the limit. Energy: uphill pumping cannot continue without an energy source. Charge: Na⁺ entry is balanced by K⁺ exit and some Cl⁻ entry, and that extra salt draws in water.
>
> **Why it matters:** "glycolysis is running faster" does not mean "the cell has more energy."
>
> **Limit:** the exact times depend on the cell's leak rates and ATP demand. Arsenate acts partly like Y but has other targets too.

> [!question] Problem B (transfer): a leak in the light  
> An intact chloroplast in bright light receives compound Z, which makes the **thylakoid membrane leaky to H⁺**. Predict $\Delta p$, ATP, O₂ release, NADPH, 3PG and RuBP. Then name one measurement that separates Z from DCMU.

> [!check]- Answer & Why
>
> 1. **$\Delta p$ ↓** (under a second to seconds): protons bypass ATP synthase.
> 2. **ATP ↓** (seconds).
> 3. **Electron flow and O₂ release ↑ briefly:** there is less back-pressure on proton pumping, just as with a mitochondrial uncoupler.
> 4. **3PG ↑, G3P ↓, RuBP ↓** (seconds): converting 3PG and rebuilding RuBP both need ATP.
> 5. **NADPH ↑**, because the Calvin cycle stops consuming it. NADP⁺ then runs low.
> 6. **Electron flow and O₂ release then fall**, because NADP⁺, the final electron acceptor, is scarce. The effect has travelled from the membrane to the stroma and back.
>
> **Separating measurement:** NADPH is **high** with Z and **low** with DCMU. Both stop sugar production, so sugar output alone cannot distinguish them.
>
> **Checks.** Carbon: the 3PG rise is limited by the RuBP available, at most 2 3PG per RuBP used. Energy: with no adequate $\Delta p$, ATP synthase cannot make ATP against its free-energy cost.
>
> **Limit:** this describes the first seconds to minutes and ignores light damage and alternative electron acceptors such as O₂. In isolated membranes supplied with an artificial acceptor, the faster O₂ release can persist.

### Retention Anchors

**Decision triggers**

| If you see... | Ask first... |
| --- | --- |
| "blocks" or "binds" | Can more substrate displace it? |
| "makes a membrane permeable" | Which gradient collapses, and what was using it? |
| "opens" a channel | Where is that ion's Nernst potential? |
| "lights off" or "fuel removed" | Which electron or carbon supply just stopped? |
| an unfamiliar name | What state variable does it change first? |

**Invariants**

- Carbon, electrons and charge must balance.
- No uphill process runs without a large enough energy source.
- A shared pool carries a disturbance to every one of its users.

**Error traps**

- Recalling a list instead of finding the touched variable.
- Stopping at the blocked step.
- Writing "ATP ↓" without saying where.
- Treating a faster pathway as proof of more ATP.
- Listing effects without their order or time scale.

**One-line method:** *Inventory, touch, local rule, propagate, time-order, check.*
