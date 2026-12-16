## Chapter 7 Synthesis: Citric Acid Cycle and Oxidative Phosphorylation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Cytosolic pyruvate"] -->|"MPC carries pyruvate- plus H+ across inner membrane"| B["Matrix pyruvate"]
  B -->|"PDH: 1 CO2 + 1 NADH"| C["Acetyl-CoA"]
  F["Other fuels: fats, amino acids"] --> C
  C -->|"acetyl 2C + oxaloacetate 4C = citrate 6C"| D["Citric acid cycle"]
  D -->|"per turn: 3 NADH + 1 FADH2"| E["Loaded carriers"]
  D -->|"step 5: substrate-level phosphorylation"| J["ATP"]
  D -->|"2 CO2 per turn"| CO["CO2 released"]
  E -->|"NADH enters Complex I, FADH2 enters Complex II"| G["Electron transport chain"]
  G -->|"electrons fall down the E0' ladder, I III IV pump H+"| H["Proton-motive force, delta p"]
  G -->|"final acceptor"| O["O2 becomes H2O"]
  G -.->|"unloads carriers, restores NAD+ and FAD"| D
  H -->|"H+ flows back through the c-ring"| I["ATP synthase"]
  I -->|"ADP + Pi become ATP"| J
  I -.->|"proton return spends delta p, so chain speeds up"| G
  K["Regulation: NADH and ATP slow, ADP and Ca2+ fast"] -.->|"gates PDH, IDH, a-KG dehydrogenase"| D
  K -.-> B
  L["Cataplerosis out, anaplerosis in"] <-->|"keeps oxaloacetate available"| D
  M["Rotenone, antimycin A, cyanide"] -.->|"delta p falls, O2 use falls"| G
  N["Oligomycin"] -.->|"delta p rises, O2 use falls"| I
  P["Uncouplers: DNP, UCP1"] -.->|"delta p falls, O2 use rises, heat"| H
  Q["Malonate, fluoroacetate, arsenite"] -.->|"intermediates pile up"| D
```

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Failure mode if confused |
| --- | --- | --- | --- |
| **Substrate-level vs oxidative phosphorylation** | **A (substrate-level):** ATP/GTP is made directly from a high-energy thioester, as at cycle step 5. It needs no membrane gradient. | **B (oxidative):** ATP is made by ATP synthase spending Δp. It needs a sealed membrane and electron flow. | Calling the cycle a major ATP source. Its direct yield is 1 GTP/ATP per turn, and its main product is loaded carriers. |
| **Complex I entry vs Complex II entry** | **A:** electrons come from matrix NADH, so 10 H⁺ are pumped per pair (I, III, IV: 4+4+2). | **B:** electrons come from FADH₂ or ubiquinone-linked entry, so 6 H⁺ are pumped per pair (III, IV only). Complex II pumps none. | Treating 2.5 and 1.5 ATP as fixed reaction facts instead of results of H⁺ counting. |
| **Pumping vs making ATP** | **A (Complexes I, III, IV):** they move H⁺ using the energy of falling electrons. | **B (ATP synthase):** it makes ATP using the return flow of H⁺. | Saying "the complexes make ATP." They are linked to the synthase only through Δp. |
| **Electron-path inhibitor vs oligomycin** | **A (rotenone, antimycin A, cyanide/CO):** the chain is blocked, so Δp **falls** and O₂ use falls. | **B (oligomycin):** the synthase is blocked, so H⁺ can't return, Δp **rises** and O₂ use falls by back-pressure. | Predicting Δp in the wrong direction. Both lower O₂ use, but Δp separates them. |
| **Oligomycin vs uncoupler** | **A (oligomycin):** H⁺ return is blocked, so there is less ATP, less O₂ use and no extra heat. | **B (DNP, UCP1):** H⁺ return bypasses the synthase, so there is little ATP, **more** O₂ use and heat. | Expecting "less ATP" to always mean "less O₂ use." Uncouplers raise respiration. |
| **PDH block vs MPC block** | **A (PDH):** pyruvate reaches the matrix, but 1 pyruvate can't become 1 acetyl-CoA + CO₂ + NADH. Pyruvate and lactate rise. | **B (MPC):** pyruvate is stuck outside the matrix. Lactate rises, and fuels that bypass the carrier can still feed the cycle. | Blaming the wrong step. Both cut glucose-derived acetyl-CoA, so ask where pyruvate is stuck. |
| **Cataplerosis vs anaplerosis** | **A (cataplerosis):** cycle intermediates are withdrawn for biosynthesis, so oxaloacetate can fall and acetyl-CoA can't enter. | **B (anaplerosis):** intermediates are added back, so the cycle can keep running despite drains. | Saying "draining an intermediate just stops the cycle," or "extra acetyl-CoA refills it." In mammals it adds no net carrier. |
| **Slow vs fast regulatory signals** | **A (NADH, ATP):** these reflect the overall energy state and slow PDH, IDH and α-KG dehydrogenase. | **B (ADP, Ca²⁺):** these signal sudden demand and speed those gates. | Treating the cycle as fixed-speed. It follows demand and carrier state. |
| **Cycle poisons: malonate, fluoroacetate, arsenite** | **Malonate:** blocks succinate dehydrogenase (Complex II), so succinate accumulates. | **Fluoroacetate (as fluorocitrate)** blocks aconitase, so citrate accumulates. **Arsenite** blocks PDH and α-KG dehydrogenase, so pyruvate and α-KG accumulate. | Reading the accumulated metabolite as the target. The blocked enzyme is the step **after** the buildup. |

### Interleaved Practice Set

> [!question] **Problem 1: The respirometer trace**  
> Isolated mitochondria are given pyruvate + malate (an NADH-linked fuel). Without ADP, O₂ use is slow. Then, one after another, you add: **(1) ADP, (2) oligomycin, (3) DNP, (4) rotenone + antimycin A.**  
> For each addition, predict whether O₂ use goes up or down and whether Δp goes up or down. Then say what happens to the matrix NADH/NAD⁺ ratio after step 3 and what that does to the cycle's dehydrogenases.

> [!check]- Answer & Why
>
> - **No ADP:** O₂ use is slow because the synthase has little to do, so H⁺ return is slow. Δp stays high and pushes back on the pumps.
> - **(1) ADP:** O₂ use **rises** and Δp **falls**. The synthase spends Δp, which removes back-pressure so the chain speeds up. This is respiratory control.
> - **(2) Oligomycin:** O₂ use **falls** and Δp **rises**. H⁺ can't return through the synthase, so back-pressure builds. It rarely falls to zero because the membrane leaks a little.
> - **(3) DNP:** O₂ use **rises to maximum** and Δp **falls**. H⁺ returns without the synthase, and the energy leaves as heat.
> - **(4) Rotenone + antimycin A:** O₂ use **falls to a small residual** (non-mitochondrial O₂ use) and Δp collapses. Electrons can no longer flow through the chain.
> - **NADH/NAD⁺ after DNP:** the chain empties carriers faster, so NADH/NAD⁺ **falls**. A low ratio releases the slow-signal brake on PDH, isocitrate dehydrogenase and α-KG dehydrogenase, so the cycle speeds up. The cycle follows the chain.

> [!question] **Problem 2: Total accounting for one glucose**  
> Completely oxidize one glucose. Glycolysis gives a net 2 ATP and 2 cytosolic NADH. Assume matrix NADH pumps 10 H⁺ per pair and quinone-entry pairs pump 6 H⁺ per pair. Assume 4 H⁺ per ATP including transport costs, and no leak.  
> (a) Build the carrier table and check it against O₂ and CO₂.  
> (b) Find the ATP total if the cytosolic NADH is handled by a shuttle that acts like matrix NADH.  
> (c) Find the ATP total if it is handled by a shuttle that enters at ubiquinone.  
> (d) What stays the same between (b) and (c)?

> [!check]- Answer & Why  
> **(a) Carriers.**
>
| Source | NADH | FADH₂ | Direct ATP | CO₂ |
| --- | --- | --- | --- | --- |
| Glycolysis | 2 (cytosolic) | 0 | 2 | 0 |
| PDH (×2 pyruvate) | 2 | 0 | 0 | 2 |
| Cycle (×2 turns) | 6 | 2 | 2 | 4 |
| **Total** | **10** | **2** | **4** | **6** |
>
> That is 10 + 2 = **12 electron pairs**. Each pair reduces ½ O₂, so **6 O₂**, matching the 6 CO₂ released.
>
> **(b) Matrix-like shuttle:** all 10 NADH pump 10 H⁺ per pair, giving 100 H⁺. The 2 FADH₂ pump 6 H⁺ each, giving 12 H⁺. The total is 112 H⁺ ÷ 4 = **28 ATP**, plus 4 direct ATP = **32 ATP**.
>
> **(c) Ubiquinone-entry shuttle:** 8 matrix NADH give 80 H⁺. The 2 FADH₂ and 2 cytosolic NADH all enter at ubiquinone, giving 4 × 6 = 24 H⁺. The total is 104 H⁺ ÷ 4 = **26 ATP**, plus 4 direct = **30 ATP**.
>
> **(d)** The shuttle changes only the ATP total. **6 CO₂, 6 O₂ and 12 electron pairs** are unchanged. The "2.5 and 1.5" shortcuts are just 10 H⁺ ÷ 4 and 6 H⁺ ÷ 4 under these assumptions, not fixed stoichiometries. Any leak would also lower the total without changing the invariants.

> [!question] **Problem 3: Three unknown cycle poisons**  
> Three compounds are tested on cultured cells. Compound **A** makes **citrate** accumulate. Compound **B** makes **succinate** accumulate. Compound **C** makes **pyruvate and α-KG** accumulate.  
> (a) Identify each compound from the chapter's poison list.  
> (b) Why does O₂ use fall under all three, even though none blocks O₂ directly?  
> (c) Would feeding the cells extra acetyl-CoA rescue the cycle? Why or why not?  
> (d) Which compound also touches the electron transport chain directly?

> [!check]- Answer & Why  
> **(a)** A is **fluoroacetate** (converted to fluorocitrate, which blocks aconitase). B is **malonate** (blocks succinate dehydrogenase). C is **arsenite** (blocks PDH and α-KG dehydrogenase). In each case the buildup sits just before the blocked step. For C, pyruvate also pushes lactate up because PDH is blocked.
>
> **(b)** Each block stops the cycle from turning, so fewer NADH and FADH₂ are made. With less fuel for the chain, there is less electron flow and less O₂ use. The cycle's dependence on O₂ is indirect, through carriers.
>
> **(c)** No. The problem is a blocked enzyme, not a shortage of acetyl-CoA. Extra acetyl-CoA also adds no net carrier in mammals, so it can't refill oxaloacetate and can't get past the block.
>
> **(d)** **Malonate**, because succinate dehydrogenase *is* Complex II. Electrons from NADH can still enter at Complex I, but the stalled cycle supplies less of them, and electrons from succinate no longer pass through Complex II.

> [!question] **Problem 4: Cyanide poisoning**  
> Cyanide blocks Complex IV in cells grown on glucose.  
> (a) Using the crossover rule, predict whether cytochrome c and ubiquinone become more reduced or more oxidized.  
> (b) Predict what happens to Δp, and to the direction of ATP synthase if Δp falls low enough.  
> (c) Predict what happens to PDH activity and the lactate:pyruvate ratio.  
> (d) A colleague says "add DNP to bypass the block." Will that work?

> [!check]- Answer & Why  
> **(a)** Everything **upstream** of the block (NADH, ubiquinone, cytochrome c) becomes **more reduced**, because electrons arrive but can't leave. Carriers downstream (O₂ side) stay oxidized or empty.
>
> **(b)** Pumping stops, so Δp **falls**. If Δp falls below the threshold for synthesis, the rotor can **reverse**, splitting ATP and pumping H⁺ out.
>
> **(c)** With no O₂ route, NAD⁺ isn't restored. NADH/NAD⁺ **rises**, which slows PDH and the cycle dehydrogenases. Glucose carbon is pushed toward lactate, so **lactate:pyruvate rises**.
>
> **(d)** **No.** An uncoupler only helps if electrons can still reach O₂. With Complex IV blocked, electrons can't reach O₂, so DNP can't restart respiration. Adding fuel at Complex II also fails, because the block lies downstream of every entry point.

### Novel Transfer Challenge

> [!question] **Cyanide-resistant respiration**  
> Some plants and fungi have an **alternative oxidase (AOX)**. It takes electrons directly from ubiquinol (the reduced ubiquinone pool) and passes them to O₂ to make water. It sits *before* Complex III and pumps **no** H⁺. Assume matrix NADH enters Complex I, 4 H⁺ per ATP as in Problem 2, and the chain is otherwise normal.  
> (a) When AOX carries the electrons, how many H⁺ are pumped per matrix NADH pair, and how many ATP does that make per NADH? Compare with the normal route.  
> (b) Predict how cyanide and antimycin A affect O₂ use in these mitochondria.  
> (c) Predict how oligomycin changes O₂ use compared with the normal chain, and explain why.  
> (d) Give one possible benefit of keeping such an oxidase.

> [!check]- Answer & Why  
> **(a)** Only Complex I pumps, so **4 H⁺** per pair instead of 10. That gives 4 ÷ 4 = **1 ATP per NADH**, compared with 10 ÷ 4 = **2.5** by the normal route. Same electrons and the same water made, but far less of the energy is captured as Δp, and the rest is released as heat.
>
> **(b)** Both are largely **ineffective**. Cyanide blocks Complex IV and antimycin A blocks Complex III, but AOX takes electrons from ubiquinol *before* either block, so electrons still reach O₂. This is the crossover rule again: the block only matters if no other route to O₂ exists downstream of the branch.
>
> **(c)** O₂ use falls **less** than in a normal chain. In the normal chain oligomycin slows respiration by raising Δp and creating back-pressure on the pumps. The AOX route pumps no H⁺, so it feels no back-pressure and keeps running. Respiratory control exists only where electron flow is coupled to pumping.
>
> **(d)** Electrons keep flowing, so NADH is still oxidized to NAD⁺ even when Δp is high or the pumped chain is blocked or overloaded. That keeps the cycle's carriers cycling and releases energy as heat, at the cost of ATP yield.
