## Chapter 8 Synthesis: Photosynthesis and Integrated Perturbation Analysis

The chapter in one sentence: **light lifts electrons from water, that lift makes NADPH and a proton gradient (then ATP), and the Calvin cycle spends both to build sugar.** A disturbance anywhere spreads through the shared pools.

### Cross-Unit Mental Model Map

Solid arrows show matter or energy moving. Dotted arrows show control, or pools returning to be recharged.

```mermaid
flowchart TD
    L["Light (photons)"] --> PSII["PSII"]
    L --> PSI["PSI"]
    W["Water"] -->|"electrons"| PSII
    W --> O2["O2 released"]
    PSII --> PQ["PQ pool"]
    PQ --> BF["b6f complex"]
    BF --> PC["Plastocyanin"]
    PC --> PSI
    PSI --> FD["Ferredoxin"]
    FD --> NADPH["NADPH"]
    FD -.->|"cyclic flow"| PQ
    BF -->|"pumps H+"| DP["Proton gradient (mostly pH)"]
    W -->|"releases H+"| DP
    DP --> SYN["ATP synthase"]
    SYN --> ATP["ATP"]
    CO2["CO2"] --> RUB["Rubisco"]
    RUBP["RuBP"] --> RUB
    RUB --> PGA["3-PGA"]
    PGA --> RED["Reduction to G3P"]
    ATP --> RED
    NADPH --> RED
    RED --> SUG["Sugar (net G3P)"]
    RED --> REG["Regeneration"]
    ATP --> REG
    REG --> RUBP
    RED -.->|"returns ADP and NADP+"| DP
    ENV["Heat or closed stomata"] -.->|"lowers CO2 to O2 ratio"| RUB
    C4["C4 or CAM"] -.->|"concentrates CO2"| RUB
    RUB -->|"with O2"| PR["Photorespiration salvage (costs energy, loses CO2)"]
    SUG -->|"at night"| MITO["Mitochondria make ATP"]
```

### Side-by-Side Discrimination Table

| Confusable pair | How A behaves | How B behaves | Failure mode to avoid |
| --- | --- | --- | --- |
| **A:** PSII vs **B:** PSI | Takes electrons from water | Boosts electrons to reach ferredoxin and NADP⁺ | Treating them as parallel chains |
| **A:** Linear vs **B:** cyclic flow | Makes NADPH, ATP and O₂ | Adds ATP only | Using cyclic flow to explain extra NADPH or O₂ |
| **A:** PSII inhibitor vs **B:** uncoupler | Electron flow stops, lumen pH rises, ATP falls | Electron flow can speed up, lumen pH rises, ATP falls | Diagnosing from ATP alone |
| **A:** PSII-to-PQ block vs **B:** b₆f block | PQ pool becomes oxidized | PQ pool becomes reduced | Forgetting to ask which side of the block a carrier is on |
| **A:** Thylakoid vs **B:** mitochondrial gradient | Mostly ΔpH | Mostly Δψ (voltage) | Judging Δp from pH alone |
| **A:** Removing light vs **B:** removing CO₂ | 3-PGA rises, RuBP falls | RuBP rises, 3-PGA falls | Saying "the cycle stops" without saying what piles up |
| **A:** Supply-limited vs **B:** demand-limited | Carriers oxidized, ATP:ADP low, Δp low | Carriers reduced, ATP:ADP high, Δp high | Assuming slow flux always means too little supply |
| **A:** Photorespiration vs **B:** mitochondrial respiration | Starts when Rubisco uses O₂; recovers carbon at an energy cost | Oxidizes fuel to make ATP | Treating both as "respiration that yields energy" |
| **A:** C₄ vs **B:** CAM | Concentrates CO₂ by separating steps in **space** | Separates steps in **time** (night and day) | Claiming either one changes Rubisco's chemistry |

### Interleaved Practice Set

Try each one before opening the answer. For each, ask: *what is touched first, and where does that effect travel?*

> [!question] Problem 1: Three mystery treatments  
> Isolated thylakoids are lit, with ADP, Pi and a plentiful artificial electron acceptor. Each treatment is applied separately and compared with the untreated sample.
>
| Treatment | O₂ release | Lumen pH | ATP formation |
| --- | --- | --- | --- |
| X | rises | rises | falls |
| Y | stops | rises | stops |
| Z | falls | falls | stops |
>
> Which is an uncoupler, which is a PSII inhibitor, and which is removal of ADP?

> [!check]- Answer & Why
>
> - **X is the uncoupler.** Protons leak back without passing through ATP synthase. The gradient shrinks, so less ATP forms, and the chain faces less back-pressure and runs faster.
> - **Y is the PSII inhibitor.** No electrons leave water, so there is no O₂ and little proton delivery to the lumen.
> - **Z is ADP removal.** The synthase has no substrate, so protons stay in the lumen (lower pH means more acidic). The larger gradient pushes back on b₆f and slows electron flow. This is demand limitation.
>
> All three reduce ATP, so ATP alone cannot separate them. O₂ and lumen pH can.

> [!question] Problem 2: Two unlabeled traces  
> A lit leaf is disturbed in two separate experiments. Within seconds:
>
> - **Trace 1:** RuBP rises, 3-PGA falls.
> - **Trace 2:** 3-PGA rises, RuBP falls.
>
> One experiment removed CO₂ and the other switched off the light. Match them, then predict what happens to the NADPH:NADP⁺ ratio and O₂ release in each.

> [!check]- Answer & Why  
> **Trace 1 is CO₂ removal.** Fixation loses its substrate, so RuBP accumulates and 3-PGA is no longer replenished. Reduction uses less NADPH, so **NADPH:NADP⁺ rises**. With less NADP⁺ available to accept electrons, **O₂ release slows strongly**.
>
> **Trace 2 is light off.** ATP and NADPH run short, so 3-PGA cannot be reduced and RuBP cannot be fully regenerated. Fixation continues briefly using leftover RuBP. **NADPH:NADP⁺ falls**, and **O₂ release stops** almost at once.
>
> Both stop sugar production, but they leave opposite fingerprints.

> [!question] Problem 3: A hot, dry afternoon  
> In the morning, a C₃ leaf has $S = 90$, $[\mathrm{CO_2}] = 8$ µM and $[\mathrm{O_2}] = 250$ µM at Rubisco. In the hot afternoon, $S = 70$ and $[\mathrm{CO_2}] = 4$ µM, with O₂ unchanged. These are illustrative values.
>
> 1. Find the oxygenation fraction $f_o$ at each time.
> 2. Per 100 Rubisco reactions, estimate the net carbon gain.
> 3. Would making more Rubisco fix the problem?

> [!check]- Answer & Why  
> Use $f_o = 1/(1 + S[\mathrm{CO_2}]/[\mathrm{O_2}])$ and net gain $\approx v_c - 0.5\,v_o$.
>
| Time | $S[\mathrm{CO_2}]/[\mathrm{O_2}]$ | $f_o$ | $v_c$ / $v_o$ per 100 | Net gain |
| --- | --- | --- | --- | --- |
| Morning | 2.88 | 0.26 | 74 / 26 | about 61 |
| Afternoon | 1.12 | 0.47 | 53 / 47 | about 29 |
>
> Net gain **per reaction** drops by about half. Two things caused it: stomata closing lowered CO₂, and heat lowered $S$.
>
> More Rubisco would give more reactions with the **same mix**. It might raise the total if Rubisco were limiting, but it would not lower $f_o$.

> [!question] Problem 4: The sugar budget  
> Consider the carbon needed for one glucose (6 CO₂), ignoring photorespiration and sugar export.
>
> 1. Using linear flow only, how many photons supply the required NADPH?
> 2. Does that flow also supply enough ATP? Use 12 H⁺ per O₂ and 4.7 H⁺ per ATP.
> 3. Glucose stores about 2,870 kJ/mol. Using 680 nm photons, what fraction of the light energy from part 1 ends up in glucose?

> [!check]- Answer & Why
>
> 1. The cycle needs 12 NADPH. Each needs 2 electrons, so 24 electrons. Linear flow uses 2 photons per electron, giving **48 photons** and 6 O₂.
> 2. $6 \times 12 = 72$ H⁺, and $72 / 4.7 \approx 15.3$ ATP. The cycle needs 18, so it is **short by about 2.7 ATP**. Cyclic flow can add ATP without adding NADPH.
> 3. One mole of 680 nm photons carries $119{,}600/680 \approx 176$ kJ. So $48 \times 176 \approx 8{,}450$ kJ, and $2{,}870 / 8{,}450 \approx$ **34%**.
>
> The real figure is lower, because cyclic flow needs extra photons and photorespiration and other losses add costs.

### Novel Transfer Challenge

> [!question] Compound Q  
> A new compound, Q, takes electrons from PSI **before they reach ferredoxin** and hands them straight to O₂. This makes superoxide, a damaging reactive form of oxygen. Q is then free to do it again.
>
> 1. In the first moments in the light, predict NADPH, the proton gradient, ATP, 3-PGA and RuBP.
> 2. Why would the damage be far worse in light than in darkness?
> 3. A classmate says, "Q is just like a PSII inhibitor, because both stop NADPH." Give one measurement that separates them.
> 4. What would you expect if a PSII inhibitor were added **before** Q?

> [!check]- Answer & Why  
> Work through it: *inventory, touch, local rule, propagate, time-order, check.* Q touches one thing first, which is the **destination of electrons leaving PSI**.
>
> **1. First moments**
>
> - **NADPH falls**, because electrons are diverted before ferredoxin.
> - **The proton gradient persists**, because water splitting and b₆f are still running.
> - **ATP is still made** at first.
> - **3-PGA rises and RuBP falls**, because reduction lacks NADPH even though ATP is present. Sugar production stalls.
>
> **Later:** reactive oxygen damages membranes and proteins. Once the thylakoid membrane leaks, the gradient and ATP fail too.
>
> **2. Light versus dark.** PSI can only pass electrons to Q after light excites it. In darkness that supply is absent, and mitochondria continue to provide ATP from stored fuel.
>
> **3. A separating measurement.** Check the lumen pH early on. With a PSII inhibitor it rises (less acidic). With Q it stays acidic at first. Measuring the PSII water-splitting activity would also work, since it continues with Q.
>
> Be careful with net O₂ exchange: Q consumes O₂ while PSII releases it. A low net reading does not prove that PSII has stopped.
>
> **4. Inhibitor first.** It should largely **protect** against Q's damage, because few electrons reach PSI for Q to pass to O₂. The leaf still cannot make sugar, though. Blocking upstream removes the harmful flow but not the loss of photosynthesis.
