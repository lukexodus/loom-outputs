## Chapter 6 Synthesis: Glycolysis and Fermentation: A Pathway as a Causal State Machine

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  subgraph U1["Unit 1: Carriers and bookkeeping"]
    A["Fuel carbon oxidized<br/>C-H and C-C become C-O"] --> B["NAD+ reduced to NADH"]
    B --> C["NADH/NAD+ ratio rises"]
    C --> D["Q rises, so delta G rises<br/>dehydrogenases slow down"]
  end
  subgraph U2["Unit 2: Investment phase"]
    E["Hexokinase traps glucose<br/>2 ATP spent in total"] --> F["PFK-1 commits<br/>strongly downhill"]
    F --> G["Aldolase and TPI<br/>6C becomes 2 x G3P"]
  end
  subgraph U3["Unit 3: Payoff phase"]
    H["GAPDH, step 6<br/>aldehyde oxidized, NAD+ becomes NADH"] --> I["1,3-BPG gives ATP<br/>substrate-level"]
    I --> J["PEP gives ATP + pyruvate"]
  end
  subgraph U4["Unit 4: Keeping it running"]
    K["Fermentation<br/>NADH electrons onto pyruvate or acetaldehyde"]
    L["Aerobic route<br/>NADH electrons to respiratory chain"]
    M["NAD+ restored"]
  end
  subgraph U5["Unit 5: Control and prediction"]
    N["ATP use rises"] --> O["ATP dips, AMP rises sharply"]
    O --> P["PFK-1 activated"]
  end
  G --> H
  H -->|"makes NADH"| B
  D -->|"slows"| H
  J --> Q["Pyruvate"]
  Q --> K
  B --> K
  B --> L
  K --> M
  L --> M
  M -->|"refills oxidized pool"| H
  P -->|"flux up"| F
  ATPNote["Net 2 ATP per glucose<br/>needs steady NAD+ supply"]
  I --> ATPNote
  M --> ATPNote
```

**How to read it:** The pathway is a loop with two jobs. It moves carbon forward (investment, then payoff), and it recycles the carrier backward (NADH to NAD+). If the recycling arrow breaks, the forward arrow stalls at GAPDH, even though fuel is plentiful. Control (Unit 5) acts at the committed step, PFK-1.

### Side-by-Side Discrimination Table

| Pair | Use **A** when… | Use **B** when… | Common failure mode |
| --- | --- | --- | --- |
| **NAD⁺/NADH** vs **FAD/FADH₂** | A: you need a diffusible 2-electron (hydride) shuttle, E°′ ≈ −0.32 V. This is the carrier of glycolysis's step 6. | B: you need a carrier usually bound to its enzyme, taking 2 electrons plus 2 protons. | Treating them as identical. Only NAD⁺/NADH is the diffusible pool that glycolysis depends on. |
| **ΔG°′** vs **ΔG** | A: comparing reactions under standard conditions. | B: judging direction or one-way status in the cell, since ΔG = ΔG°′ + 5.93 log₁₀Q at 310 K. | Calling a step "one-way" just because ΔG°′ is large, or "reversible" because it is small. Always use cell conditions. |
| **Near-equilibrium step** vs **one-way step** | A: ΔG ≈ 0 and the step tracks its neighbors (steps 2, 4, 5). | B: ΔG strongly negative and the step sets direction (steps 1 and 3, and in the payoff phase the late steps). | Predicting that a block "backs up" past a one-way step. Backup travels through near-equilibrium steps and stops at the nearest one-way step. |
| **Step-level substrate-level phosphorylation** vs **trapping phosphorylation** | A: an enzyme moves phosphate from a donor to ADP, making ATP (1,3-BPG, PEP). | B: ATP's phosphate is put onto a sugar to add charge and commit it (hexokinase, PFK-1). | Mixing up which direction the phosphate moves. In the investment phase ATP is spent, and in the payoff phase it is made. |
| **Fermentation** vs **aerobic route** | A: no respiratory chain available, so NADH's electrons go onto pyruvate (lactate) or acetaldehyde (ethanol). | B: the respiratory chain accepts NADH's electrons. | Saying fermentation "makes ATP." It makes 0 ATP. It regenerates NAD⁺ so glycolysis's net 2 ATP can continue. |
| **Yield** vs **rate** vs **level** | Yield: ATP per glucose (net 2 in glycolysis). Rate: ATP per second. Level: ATP concentration. | All three are different quantities. | Using one word for all three. A sprinting muscle raises the rate while the level barely moves and the yield stays 2. |
| **"Rate-limiting enzyme"** vs **shared control** | A: a handy shortcut for the main committed step (PFK-1). | B: the fuller picture, where control is shared and depends on conditions. | Assuming a weak inhibitor on a step with spare capacity must cut flux. It may barely change it. |
| **Lactate as "waste"** vs **lactate as redox product** | A: nothing, because this view is refuted. | B: LDH is reversible, and lactate is the balanced product of NAD⁺ regeneration and can be reused. | Treating lactate as a dead end. |

### Interleaved Practice Set

> [!question]  
> **Problem 1: A stalled cell.** A cell has no oxygen (so no respiratory chain use of NADH), and its LDH is blocked by a drug. Plenty of glucose is available. (a) What happens to NADH/NAD⁺ and why? (b) At GAPDH, suppose ΔG is −6 kJ/mol before the drug. If NADH/NAD⁺ rises tenfold and nothing else changes, what is the new ΔG, and what happens to the ratio J_rev/J_fwd? (RT ≈ 2.58 kJ/mol at 310 K.) (c) Which two metabolites near GAPDH change in which direction?

> [!check]- Answer & Why  
> **(a)** NAD⁺ is a limited, reusable carrier (NAD⁺ + NADH = constant). With no regeneration, GAPDH keeps converting NAD⁺ to NADH, so NADH/NAD⁺ rises and the oxidized pool drains.
>
> **(b)** A tenfold rise in NADH/NAD⁺ raises Q tenfold, so ΔG rises by about 5.93 kJ/mol, from −6 to about −0.07 kJ/mol. Before, J_rev/J_fwd ≈ e^(−6/2.58) ≈ 0.10. After, it is ≈ e^(−0.07/2.58) ≈ 0.97, so the reverse flux nearly cancels the forward flux and net flux almost stops. The numbers are hypothetical, but the direction and size of the effect are the point.
>
> **(c)** Block or stall at step 6 means the metabolite just before it (G3P) piles up, and those after it (1,3-BPG and onward) fall. The ATP-making steps starve even though fuel is not the limit.

> [!question]  
> **Problem 2: A blocked splitting step.** A drug blocks aldolase (step 4). Predict the early response of: (a) F1,6BP, (b) G6P and F6P, (c) G3P and DHAP, (d) NADH production and net ATP. Where does the backup stop, and why?

> [!check]- Answer & Why  
> Use the crossover rule: the metabolite before the block rises, and those after it fall.
>
> **(a)** F1,6BP rises. Step 3 (PFK-1) is strongly downhill, so it keeps producing F1,6BP.
>
> **(b)** G6P and F6P rise only modestly. Steps 2 is near-equilibrium, so it tracks its neighbors, but step 1 is strongly downhill, so the backup does not travel past the nearest one-way step upstream of the block.
>
> **(c)** G3P and DHAP fall, because aldolase no longer supplies them.
>
> **(d)** With little G3P, GAPDH makes less NADH, and the payoff steps make less ATP. Meanwhile ATP spent in steps 1 and 3 is not repaid, so the cell loses ATP with no payoff. This describes the early response, before compensation.

> [!question]  
> **Problem 3: A sprint.** A muscle cell suddenly uses ATP much faster, and oxygen delivery cannot keep up. (a) What happens to ATP concentration, AMP, and PFK-1 activity? (b) What happens to ATP per glucose, ATP per second, and ATP concentration? (c) How does the cell keep GAPDH running, and does that step make ATP?

> [!check]- Answer & Why  
> **(a)** ATP use rises, so ATP dips slightly and AMP rises sharply. AMP (with ADP) activates PFK-1, so flux increases.
>
> **(b)** Yield (ATP per glucose) stays at net 2. Rate (ATP per second) rises because more glucose flows through. Level (ATP concentration) is held roughly steady, since the rise in production offsets the rise in use.
>
> **(c)** With limited respiratory-chain capacity, NADH's electrons go onto pyruvate through LDH, making lactate and regenerating NAD⁺. This step makes 0 ATP. Its role is to keep NAD⁺ available so GAPDH and the ATP-making steps keep going.

> [!question]  
> **Problem 4: Bookkeeping meets pathway state.** Use carbon bookkeeping (C–H = −1, C–O = +1, C–C = 0; a C=O counts as two C–O bonds). (a) Compute the combined oxidation state of C1 and C2 in G6P and in F6P (step 2: C1 is an aldehyde carbon in G6P, and C2 is a CHOH). In F6P, C1 is CH₂OH and C2 is a ketone. (b) Compute the oxidation state of the aldehyde carbon in G3P and of the same carbon in 1,3-BPG (C(=O)–O–P). (c) Which step needs a carrier, and what does that say about how you identify near-equilibrium steps?

> [!check]- Answer & Why  
> **(a)** G6P: C1 aldehyde = C=O (+2) + C–H (−1) = +1; C2 = C–O (+1) + C–H (−1) = 0; total +1. F6P: C1 = C–O (+1) + two C–H (−2) = −1; C2 ketone = C=O (+2) = +2; total +1. No net change, so no electrons move and no carrier is needed.
>
> **(b)** G3P aldehyde carbon: +1. In 1,3-BPG: C=O (+2) + C–O (+1) = +3. The carbon is oxidized by 2, so two electrons are released and one NAD⁺ is reduced to NADH. That is step 6, giving 2 NADH per glucose.
>
> **(c)** Only step 6 needs a carrier. But bookkeeping alone cannot tell you which steps are near-equilibrium or one-way. That requires ΔG under cell conditions (including Q), not the type of reaction or ΔG°′. Oxidation states are bookkeeping, not literal charges.

### Novel Transfer Challenge

> [!question]  
> **Glycerol as a fuel.** A hypothetical cell lives without oxygen and only has LDH for regeneration. It is fed **glycerol** instead of glucose. Assume the cell converts glycerol into DHAP by spending 1 ATP and producing 1 NADH. From DHAP, it uses the normal payoff phase to reach pyruvate. (a) How many ATP are net-produced per glycerol? (b) How many NADH are made per glycerol, and how many can LDH consume if the one pyruvate goes to lactate? (c) What happens over time, and which step stalls? Is fuel the limit? (d) Which investment-phase steps does glycerol bypass, and what does that imply about PFK-1's control of glycerol use? (e) If the NAD⁺ problem is partially relieved by a respiratory chain, what does that change?

> [!check]- Answer & Why  
> **(a)** Glycerol → DHAP costs 1 ATP. DHAP isomerizes to G3P via TPI (near-equilibrium, no cost). Then the payoff phase makes 2 ATP (steps 7 and 10) for the single G3P. Net = +2 − 1 = **+1 ATP per glycerol**.
>
> **(b)** NADH made: 1 (glycerol → DHAP, as assumed) + 1 (GAPDH) = **2 NADH**. LDH converts 1 pyruvate to lactate, consuming only **1 NADH**. So 1 NADH is left over per glycerol. Glucose is balanced (2 NADH made, 2 consumed by 2 lactate), but glycerol is a more reduced fuel, so fermentation alone cannot rebalance it.
>
> **(c)** NADH accumulates, NADH/NAD⁺ rises, Q for GAPDH rises, ΔG becomes less negative, and flux falls. By the plug-in rule, each tenfold rise costs about 5.9 kJ/mol. GAPDH (and the dehydrogenase step that makes NADH from glycerol-derived carbon) stalls first. Fuel is not the limit. The oxidized carrier pool is.
>
> **(d)** Glycerol enters at DHAP and bypasses hexokinase and PFK-1, the two strongly downhill investment steps. So the AMP/ATP regulation of PFK-1 does not gate its entry, which shows that "the rate-limiting enzyme" is a shortcut, not a law: control depends on where the carbon enters and on the conditions.
>
> **(e)** With a respiratory chain to accept NADH's electrons (the aerobic route), the extra NADH can be reoxidized, so the pathway keeps running and the net +1 ATP per glycerol continues (boundary: assumes glycolysis-level reasoning only, and cells with strong mitochondrial supply behave differently from this simplified picture).
